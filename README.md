# GVC1D 局部細節補強實驗

**在 nano4 的 FourPeople 實測中，只為海報小字加一段 H.264 側流，就讓該區域的 RGB PSNR 從 17.920 dB 提升到 31.284 dB。** 這組設定多用 36.892 kbps，約等於 GVC1D QP 7 主碼率的 8.2%。

## 想解決的問題

FourPeople 的 GVC1D 重建仍看得出畫面後方有一張海報，但小字的筆畫可能偏離原圖。對文字而言，少一筆就可能改變可讀性，整張影格的畫質分數也可能掩蓋這麼小的區域。因此實驗先確認 GVC1D 各 QP 的碼率與全圖畫質，再固定 QP 7，只對海報區域增加資料，量出局部改善及對應的額外成本。

## 實驗怎麼做

1. **固定輸入。** 使用課程提供的 FourPeople（TestSeq3），共 120 幀，1280 × 720，60 fps，片長 2 秒。nano4 上先以 SHA-256 核對 YUV；量測原圖時，依 BT.709 limited-range 轉成 RGB。
2. **建立 GVC1D 基準。** 用相同的 32×16 模型權重跑 QP 0、2、4、7，記錄直接推論的逐幀畫質。隊員原先的寫檔腳本固定 QP 7；本 repo 的 `enable_qp.py` 在工作副本加入 `--qp`，讓同一條編碼流程可為四組設定分別生成 .gvc。寫完後重新解碼，逐幀驗證解碼重建與同次編碼端重建一致。
3. **裁切並壓縮海報。** 每一幀都從原始 RGB 影格裁出同一個矩形，左上角為 `(112, 36)`，大小 `292 × 54`，約占全圖 1.71%。把連續 120 塊裁圖當成一部 60 fps 小影片，使用 FFmpeg 的 `libx264rgb` 以 CRF 34、28、22 分別編碼。側流傳的是原始裁切影像的壓縮版本。
4. **解碼、回貼、比較。** 把 H.264 側流解碼成同尺寸的 RGB 裁圖，檢查幀數與原片相符。計算每一幀同位置的像素誤差，再輸出幀索引 24、48、72、96 的原圖、基準和各組補丁並排圖。另把 CRF 34 的裁圖貼回對應的 QP 7 重建，輸出四張全畫面 PNG，供檢查文字和填補邊界。

### 指標與計算方式

| 指標 | 計算範圍 | 怎麼解讀 |
|---|---|---|
| 實際碼率 | 完整 .gvc 或 H.264 檔案 | 檔案 bytes × 8 ÷ 2 秒 ÷ 1000。合計碼率為兩個檔案的碼率相加。 |
| MS-SSIM ↑ | GVC1D 直接推論的整張重建影格 | 觀察全圖結構相似度，越高越好。 |
| LPIPS ↓ | GVC1D 直接推論的整張重建影格 | 觀察重建與原圖的感知特徵距離，越低越好。 |
| 海報 RGB PSNR ↑ | 120 幀固定裁切區域 | 將全部 RGB 像素的平方誤差一起平均成 MSE，再算 `10 × log10(255² / MSE)`。越高表示該區像素越接近原圖。 |

海報 PSNR 的基準是既有的 QP 7 直接推論重建；主碼率來自獨立的 .gvc 編解碼測試。逐幀一致性驗證的是同一次編碼與解碼的重建，無法用來判定重建與原始影格相差多少。

## nano4 結果

| 設定 | 完整主碼流（kbps） | MS-SSIM ↑ | LPIPS ↓ |
|---|---:|---:|---:|
| QP 0 | 54.816 | 0.837233 | 0.139694 |
| QP 2 | 104.944 | 0.874469 | 0.104960 |
| QP 4 | 198.076 | 0.900163 | 0.085686 |
| QP 7 | 450.728 | 0.919584 | 0.070786 |

| 海報補丁 | 額外碼率（kbps） | 合計碼率（kbps） | 海報 PSNR（dB）↑ |
|---|---:|---:|---:|
| 無，QP 7 | 0 | 450.728 | 17.920 |
| CRF 34 | 36.892 | 487.620 | 31.284 |
| CRF 28 | 114.460 | 565.188 | 34.448 |
| CRF 22 | 464.292 | 915.020 | 37.117 |

### 只調整 GVC1D 的 QP

在這支影片和這組權重上，QP 0、2、4、7 的實測碼率依序上升，MS-SSIM 也上升、LPIPS 下降。以 QP 4 到 QP 7 為例，碼率從 **198.076 增至 450.728 kbps**，約是原來的 2.28 倍；MS-SSIM 從 0.900163 升至 0.919584，LPIPS 從 0.085686 降至 0.070786。這說明較高碼率的設定有改善全圖畫質。QP 7 已是這四組中碼率最高的一組，而它的海報區域仍有重建誤差，因此接下來保持 QP 7，單獨測局部補丁。

### 局部補丁的碼率取捨

| 設定變化 | 這一步多用的碼率 | 這一步增加的海報 PSNR |
|---|---:|---:|
| QP 7 → 加 CRF 34 | +36.892 kbps | +13.364 dB |
| CRF 34 → CRF 28 | +77.568 kbps | +3.164 dB |
| CRF 28 → CRF 22 | +349.832 kbps | +2.669 dB |

最小的 CRF 34 側流只有 **9,223 bytes**。加入後，海報的 RGB 均方誤差約降到基準的 **1/22**，合計碼率從 450.728 增到 487.620 kbps。CRF 22 取得表中最高的局部 PSNR，但它光是補丁就用了 464.292 kbps，比主碼流還大。就這三個測點而言，最大的局部畫質增幅出現在第一次加入側流，後續增加碼率換到的 PSNR 增幅較小。

### 可以下的結論

這個實驗支持在固定區域額外分配少量碼率，可以讓該區的重建更接近原圖。**PSNR 的改善代表像素誤差下降；文字是否逐字正確，仍要看局部圖或另做辨識評分。** 這次固定了單支影片與單塊海報，主碼流加側流使用了更多總碼率。若要評估相同總碼率下的編碼效率，需要在同一預算下比較整幅編碼與局部補丁，也要量合成後的全圖畫質。

原型以固定座標回貼，合計碼率未計入封裝、區域座標或同步訊號。全圖 MS-SSIM 與 LPIPS 表僅涵蓋 GVC1D 基準，本次未重算補丁後的全影片指標。

## 重跑實驗

1. 準備 [隊員的 GVC1D 評估專案（固定版本）](https://github.com/harry0816web/NYCU-Video-Compression-Final-Project/tree/8844ede18834bf1b2a88fa5068f0596e26c24fc1)、官方模型權重、課程提供的 TestSeq3.yuv、FFmpeg（含 libx264rgb）與熵編碼擴充。跟隨該專案 README 的目錄配置及建置步驟。研究模型來自 [官方 GVC1D](https://github.com/GVC1D/GVC1D)。
2. 安裝此 repo 的局部測試依賴，並在隊員專案的工作副本加入 QP 參數。以下指令從此 repo 根目錄執行。

```bash
python -m pip install -r requirements.txt
python enable_qp.py ../GVC1D
mkdir -p outputs/source
ffmpeg -v error -f rawvideo -pixel_format yuv420p -video_size 1280x720 \
  -framerate 60 -i ../test/TestSeq3.yuv -frames:v 120 \
  -vf 'scale=in_color_matrix=bt709:in_range=tv:out_range=pc,format=rgb24' \
  outputs/source/im%05d.png
```

3. 用隊員專案跑直接推論及位元流。nano4 原始紀錄使用該機已有的 GVC1D 驗證環境；下列指令提供以公開專案重跑的入口，硬體或推論版本差異可能使數字略有變動。

```bash
(
  cd ../GVC1D
  python evaluate_yuv.py --sequence TestSeq3 --qps 0 2 4 7 \
    --output-dir ../gvc1d-texture-enhancement/outputs/quality
  for qp in 0 2 4 7; do
    python evaluate_bitstream.py --sequence TestSeq3 --qp "$qp" \
      --output-dir "../gvc1d-texture-enhancement/outputs/actual-qp$qp"
  done
)
```

4. 跑局部補丁。若使用 nano4 既有驗證輸出，將 `--baseline` 指向 QP 7 的 `recon/`。

```bash
python roi_sidecar.py --original outputs/source \
  --baseline outputs/quality/TestSeq3_GVC1D_qp7_fp16/recon \
  --output outputs/sidecar
```

輸出包含三個 H.264 側流、PSNR CSV、四個同幀裁切對照及四張全畫面修補樣本。已量測的數據在 [GVC1D 結果](results/gvc1d.csv) 與 [海報補丁結果](results/sidecar.csv)。

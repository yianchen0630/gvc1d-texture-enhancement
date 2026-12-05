# GVC1D 局部細節補強實驗

在 nano4 用 FourPeople（TestSeq3，720p60，120 幀）測試是否值得為海報小字額外分配碼率。主畫面使用 GVC1D。另將固定的海報區域裁成一段 H.264 側流，解碼後貼回原位。這個實驗的補丁直接編碼原始裁切影像。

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

CRF 34 在這三組中使用最少額外資料，海報區域 PSNR 提高 13.364 dB，總碼率增加約 8.2%。PSNR 由 120 幀海報區域的 RGB 均方誤差計算。座標固定為左上角 (112, 36)、大小 292 × 54。原圖、基準及補丁用相同的座標和影格比對。

主碼率由完整 .gvc 檔案大小計算，每組 120 幀均通過位元流解碼一致性檢查。MS-SSIM／LPIPS 和補丁基準來自直接推論。合計碼率加總 .gvc 與 H.264 側流的檔案大小，原型以固定座標回貼，未計入封裝或座標訊號。這次只測一段影片和一塊區域，沒有做逐字辨識評分、同碼率比較或補丁後的全圖 MS-SSIM／LPIPS。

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

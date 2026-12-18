# Results

Input: 960x540, 15.00 fps, 322 frames (21.5 s)

## All runs

| method   |   base_qp |   size_mb |   bitrate_kbps |   storage_reduction_pct |   psnr |   ssim |   roi_psnr |   event_psnr |   idle_psnr |   vmaf |   det_f1 |   ms_per_frame |
|:---------|----------:|----------:|---------------:|------------------------:|-------:|-------:|-----------:|-------------:|------------:|-------:|---------:|---------------:|
| fixed    |        22 |     0.96  |        357.902 |                   0     | 40.142 |  0.983 |     39.712 |       40.171 |      40.006 | 95.81  |    0.821 |          6.742 |
| fixed    |        27 |     0.574 |        214.096 |                   0     | 39.343 |  0.978 |     38.6   |       39.385 |      39.146 | 93.599 |    0.753 |          6.487 |
| fixed    |        32 |     0.349 |        130.196 |                   0     | 39.728 |  0.97  |     38.072 |       39.765 |      39.554 | 88.896 |    0.606 |          5.779 |
| fixed    |        37 |     0.214 |         79.7   |                   0     | 37.276 |  0.956 |     35.418 |       37.315 |      37.09  | 80.59  |    0.457 |          6.481 |
| motion   |        22 |     0.96  |        357.908 |                  -0.002 | 40.142 |  0.983 |     39.712 |       40.171 |      40.006 | 95.81  |    0.821 |         11.938 |
| motion   |        27 |     0.575 |        214.102 |                  -0.003 | 39.343 |  0.978 |     38.6   |       39.385 |      39.146 | 93.599 |    0.753 |         11.335 |
| motion   |        32 |     0.349 |        130.203 |                  -0.005 | 39.728 |  0.97  |     38.072 |       39.765 |      39.554 | 88.896 |    0.606 |         11.845 |
| motion   |        37 |     0.214 |         79.707 |                  -0.008 | 37.276 |  0.956 |     35.418 |       37.315 |      37.09  | 80.59  |    0.457 |         10.697 |
| ai_qp    |        22 |     0.942 |        351.107 |                   1.898 | 40.09  |  0.983 |     39.695 |       40.139 |      39.859 | 95.698 |    0.821 |         43.597 |
| ai_qp    |        27 |     0.564 |        210.003 |                   1.912 | 39.436 |  0.977 |     38.601 |       39.441 |      39.414 | 93.332 |    0.753 |         42.914 |
| ai_qp    |        32 |     0.343 |        127.719 |                   1.903 | 39.546 |  0.969 |     38.024 |       39.654 |      39.056 | 88.42  |    0.585 |         42.581 |
| ai_qp    |        37 |     0.21  |         78.193 |                   1.892 | 37.08  |  0.955 |     35.362 |       37.197 |      36.555 | 79.842 |    0.423 |         42.374 |
| ai       |        22 |     0.977 |        363.915 |                  -1.68  | 32.34  |  0.948 |     39.511 |       31.659 |      39.897 | 66.991 |    0.821 |         64.199 |
| ai       |        27 |     0.592 |        220.541 |                  -3.011 | 32.233 |  0.944 |     38.433 |       31.564 |      39.427 | 64.828 |    0.737 |         63.997 |
| ai       |        32 |     0.36  |        134.041 |                  -2.953 | 32.293 |  0.939 |     37.898 |       31.646 |      38.867 | 60.721 |    0.588 |         63.106 |
| ai       |        37 |     0.217 |         80.759 |                  -1.328 | 31.794 |  0.929 |     35.235 |       31.25  |      36.335 | 54.085 |    0.418 |         62.591 |


## BD-rate vs. fixed H.264 (negative = fewer bits for the same quality)

| method   |   BD-rate psnr (%) |   BD-rate ssim (%) |   BD-rate roi_psnr (%) |   BD-rate event_psnr (%) |
|:---------|-------------------:|-------------------:|-----------------------:|-------------------------:|
| motion   |               -0   |                0   |                    0   |                     -0   |
| ai_qp    |             3069.5 |                2.3 |                    3   |                    209.8 |
| ai       |              nan   |              nan   |                    9.9 |                    nan   |


Notes: PSNR/SSIM are on luma over all frames. ROI-PSNR is measured only inside moving objects (people, moving vehicles) detected on the original video. Event/Idle PSNR split frames into activity vs. empty periods (ground truth if an events file is given). det_f1 compares detections on the decoded video with detections on the original (all objects, including parked vehicles). storage_reduction_pct compares file size with fixed H.264 at the same base QP; BD-rate compares at equal quality and is the fairer number.

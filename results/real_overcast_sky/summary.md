# Results

Input: 960x540, 15.00 fps, 180 frames (12.0 s)

## All runs

| method   |   base_qp |   size_mb |   bitrate_kbps |   storage_reduction_pct |   psnr |   ssim |   roi_psnr |   event_psnr |   idle_psnr |   vmaf |   det_f1 |   ms_per_frame |
|:---------|----------:|----------:|---------------:|------------------------:|-------:|-------:|-----------:|-------------:|------------:|-------:|---------:|---------------:|
| fixed    |        22 |     1.334 |        889.451 |                   0     | 40.581 |  0.981 |        nan |          nan |      40.581 | 92.115 |        1 |         11.968 |
| fixed    |        27 |     0.74  |        493.403 |                   0     | 39.793 |  0.976 |        nan |          nan |      39.793 | 84.626 |        1 |         12.565 |
| fixed    |        32 |     0.422 |        281.466 |                   0     | 38.511 |  0.967 |        nan |          nan |      38.511 | 72.874 |        1 |         10.776 |
| fixed    |        37 |     0.247 |        164.659 |                   0     | 36.816 |  0.954 |        nan |          nan |      36.816 | 57.153 |        1 |         10.356 |
| motion   |        22 |     1.334 |        889.463 |                  -0.001 | 40.581 |  0.981 |        nan |          nan |      40.581 | 92.115 |        1 |         21.503 |
| motion   |        27 |     0.74  |        493.415 |                  -0.002 | 39.793 |  0.976 |        nan |          nan |      39.793 | 84.626 |        1 |         19.912 |
| motion   |        32 |     0.422 |        281.477 |                  -0.004 | 38.511 |  0.967 |        nan |          nan |      38.511 | 72.874 |        1 |         18.808 |
| motion   |        37 |     0.247 |        164.67  |                  -0.007 | 36.816 |  0.954 |        nan |          nan |      36.816 | 57.153 |        1 |         17.523 |
| ai_qp    |        22 |     1.018 |        678.825 |                  23.681 | 40.244 |  0.979 |        nan |          nan |      40.244 | 89.399 |        1 |         49.302 |
| ai_qp    |        27 |     0.566 |        377.517 |                  23.487 | 39.375 |  0.972 |        nan |          nan |      39.375 | 79.596 |        1 |         47.735 |
| ai_qp    |        32 |     0.327 |        218.138 |                  22.499 | 37.895 |  0.961 |        nan |          nan |      37.895 | 65.432 |        1 |         44.02  |
| ai_qp    |        37 |     0.193 |        128.811 |                  21.771 | 35.574 |  0.945 |        nan |          nan |      35.574 | 47.607 |        1 |         44.573 |
| ai       |        22 |     1.018 |        678.825 |                  23.681 | 40.244 |  0.979 |        nan |          nan |      40.244 | 89.399 |        1 |         46.462 |
| ai       |        27 |     0.566 |        377.517 |                  23.487 | 39.375 |  0.972 |        nan |          nan |      39.375 | 79.596 |        1 |         47.06  |
| ai       |        32 |     0.327 |        218.138 |                  22.499 | 37.895 |  0.961 |        nan |          nan |      37.895 | 65.432 |        1 |         45.266 |
| ai       |        37 |     0.193 |        128.811 |                  21.771 | 35.574 |  0.945 |        nan |          nan |      35.574 | 47.607 |        1 |         43.199 |


## BD-rate vs. fixed H.264 (negative = fewer bits for the same quality)

| method   |   BD-rate psnr (%) |   BD-rate ssim (%) |   BD-rate roi_psnr (%) |   BD-rate event_psnr (%) |
|:---------|-------------------:|-------------------:|-----------------------:|-------------------------:|
| motion   |                  0 |                0   |                    nan |                      nan |
| ai_qp    |                 -4 |                2.4 |                    nan |                      nan |
| ai       |                 -4 |                2.4 |                    nan |                      nan |


Notes: PSNR/SSIM are on luma over all frames. ROI-PSNR is measured only inside moving objects (people, moving vehicles) detected on the original video. Event/Idle PSNR split frames into activity vs. empty periods (ground truth if an events file is given). det_f1 compares detections on the decoded video with detections on the original (all objects, including parked vehicles). storage_reduction_pct compares file size with fixed H.264 at the same base QP; BD-rate compares at equal quality and is the fairer number.

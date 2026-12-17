# ICCAD2023_benchmarks-part1（ICCAD 2023 CAD Contest 測資，第 1／2 個）

[ICCAD 2023 CAD Contest](https://www.iccad-contest.org/2023/Problems.html) 三題的題目說明、測資、評分工具和結果。整份約 0.75 GB，分成兩個 repo，每個不超過約 0.5 GB：

| Repo | 內容 |
|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/ICCAD2023_benchmarks-part1)（這個） | Problem A、B 全部；Problem C 的文件、產生腳本、real／hidden-real 測資、fake 測資 `current_map00`～`49` |
| [part2](https://github.com/chihyu-wang-tsmc/ICCAD2023_benchmarks-part2) | Problem C fake 測資 `current_map50`～`99` |

2026-12-17 下載，內容沒有修改。

## 來源

官網 [Problems 頁](https://www.iccad-contest.org/2023/Problems.html)的每個檔案都是一個 Google Drive 連結，共 28 個。`MANIFEST.tsv` 逐一列出官網上的名稱、Drive 檔名、大小、Drive 連結、這裡的存放位置、SHA-256 和核對方式。Google Drive 不提供雜湊值，所以從 Drive 下載的檔案都核對了位元組數；`SHA256SUMS` 是下載時算的。

| 題目 | 出題單位 | 來源 |
|---|---|---|
| A: Multi-bit Large-scale Boolean Matching | Cadence | 官網 Google Drive |
| B: 3D Placement with Macros | Synopsys | 官網 Google Drive；case4 見下方說明 |
| C: Static IR Drop Estimation Using Machine Learning | Arizona State University、Steel Perlot、The OpenROAD Project | 文件取自官網 Google Drive；測資、簡報、論文、腳本取自出題方的官方 GitHub [ASU-VDA-Lab/ML-for-IR-drop](https://github.com/ASU-VDA-Lab/ML-for-IR-drop)（commit `bda90cb`，2024-02-22，BSD-3-Clause） |

## Problem A（`ProblemA/`）

| 官網名稱 | 檔案 | 大小（bytes） |
|---|---|---|
| 題目說明（04/13） | `cad_contest_2023_a_v08_20230413.pdf` | 1,051,753 |
| cases（06/14） | `ProblemA_testcase_release_20230614.tar.gz`：`release/case01`～`case10`，每個有 `circuit_1.v`、`circuit_2.v`、`input` | 455,755 |
| hidden cases（12/28） | `ProblemA_hidden.tar.gz`：`ProblemA_hidden/case11`～`case20`，格式同上 | 2,507,978 |
| Q&A（08/09） | `Problem A_QA_0809.pdf` | 87,985 |
| alpha test（07/01） | `2023CAD_Alpha Test results_Problem A.pdf` | 13,199 |
| beta test（08/09） | `2023CAD_Beta Test results_Problem A.pdf` | 13,342 |

官網沒有提供 Problem A 的評分工具。

## Problem B（`ProblemB/`）

| 官網名稱 | 檔案 | 大小（bytes） |
|---|---|---|
| 題目說明 | `2023 Problem B - 3D Placement with Macros.pdf` | 1,050,445 |
| case1（05/22） | `ProblemB_case1_0522.txt` | 824 |
| case2（05/12） | `ProblemB_case2.txt` | 1,154,648 |
| case3（08/16） | `ProblemB_case3_20230816.txt` | 10,056,421 |
| case4（08/16） | `ProblemB_case4_20230816.txt.part00`、`.part01`（合併方式見下） | 67,241,210 |
| hidden case2（08/21）、hidden case2 v1（11/10） | `ProblemB_case2_h_v1.txt`（官網兩個連結是同一個檔，SHA-256 相同，只存一份） | 1,175,697 |
| hidden case2 v2（11/10） | `ProblemB_case2_h_v2.txt` | 1,175,697 |
| hidden case3（11/10） | `ProblemB_case3_h.txt` | 10,056,426 |
| hidden case4（11/10） | **沒有收錄**，見下方 | 67,238,592 |
| evaluator（04/18） | `ProblemB_evaluator_20230418`（Linux x86-64 執行檔，用前 `chmod +x`） | 1,028,048 |
| Q&A（08/22） | `Problem B_QA_0822.pdf` | 78,584 |
| alpha test（07/11） | `2023CAD_Alpha Test results_Problem B.pdf` | 74,274 |
| beta test（08/14） | `2023CAD_Beta Test results_Problem B.pdf` | 74,603 |
| final result（12/11） | `Problem B.pdf` | 43,083 |

**case4 的來源**：Drive 上的檔案超過下載工具 10 MB 的上限，所以改從 [coherent17/2023-ICCAD-Problem-B](https://github.com/coherent17/2023-ICCAD-Problem-B)（commit `8f562d9`，2023-08-31，MIT）的 `Testcase/ProblemB_case4.txt` 取得。它的位元組數和 Drive 上的 `ProblemB_case4_20230816.txt` 完全相同，同一個 repo 裡的 case1～case3 也和 Drive 檔逐位元相同（SHA-256 一致），但 case4 本身沒能和 Drive 比對雜湊。

case4 切成 49 MiB 的分割檔，用前合併並核對：

```bash
cd ProblemB
cat ProblemB_case4_20230816.txt.part00 ProblemB_case4_20230816.txt.part01 > ProblemB_case4_20230816.txt
cd .. && grep 'ProblemB/ProblemB_case4_20230816.txt$' SHA256SUMS | sha256sum -c
```

## Problem C（`ProblemC/`）

`ProblemC/official_drive/`（官網 Google Drive）：

| 官網名稱 | 檔案 | 大小（bytes） |
|---|---|---|
| 題目說明（06/23） | `Problem_C_ Static_IR Drop_Estimation_Using_Machine_Learning_v5.pdf` | 913,808 |
| Q&A（08/28） | `Problem C_QA_0828.pdf` | 584,777 |
| alpha test（07/28） | `2023CAD_Alpha Test results_Problem C update.pdf` | 15,295 |
| beta test（08/25） | `2023CAD_Beta Test results_Problem C.pdf` | 18,322 |

`ProblemC/ASU-VDA-Lab_ML-for-IR-drop/`（出題方官方 GitHub，原樣複製；原 `README.md` 改名為 `README_official.md`）：

| 路徑 | 內容 |
|---|---|
| `benchmarks/real-circuit-data/` | 官網「cases of real circuit data」：testcase1～6、11、12、17、18，每個有 `netlist.sp`、`current_map.csv`、`eff_dist_map.csv`、`pdn_density.csv`、`ir_drop_map.csv`（236 MB） |
| `benchmarks/hidden-real-circuit-data/` | 官網「hidden cases of real circuit data」：testcase7～10、13～16、19、20，格式同上，另有 `list_testcase.txt`（285 MB） |
| `benchmarks/fake-circuit-data/` | 官網「cases of fake circuit data」：`current_map00`～`99`，每組 5 個檔（`.sp`、`_current.csv`、`_eff_dist.csv`、`_pdn_density.csv`、`_ir_drop.csv`）。00～49 在 part1，50～99 在 part2（共 3.0 GB） |
| `doc/` | 出題方的題目說明 `contest-description.pdf`（和官網 v5 不是同一個檔）、ICCAD 2023 簡報（pdf、pptx）、invited paper、決賽分數 `ICCAD-Final-Scores-Release.xlsx` |
| `src/` | 產生測資和算 IR drop 的 Python 腳本 |
| `LICENSE` | BSD-3-Clause |

官網上 C 題的三包測資是 tar.gz（`real-circuit-data_20230615.tar.gz` 43,325,446、`hidden-real-circuit-data.tar.gz` 50,076,989、`fake-circuit-data_20230623.tar.gz` 564,922,943 bytes），都超過下載工具的上限，所以改收出題方 GitHub 上解壓後的檔案。把這三個資料夾重新用 gzip 打包，大小分別是 43,325,945、49,989,427、564,930,995 bytes，和官網那幾包相差不到 0.2%，但沒能逐檔比對。官網沒有提供 C 題的評分程式；評分方式寫在題目說明裡。

## 沒有收錄

- Problem B hidden case4（`ProblemB_case4_h.txt`，67,238,592 bytes）：超過下載工具的 10 MB 上限，也找不到可核對的副本。官網連結：<https://drive.google.com/file/d/13xebJeUVQqMKPNVrPZ6iFEW1YyP3lHU6/view>
- Problem C 官網的三包 tar.gz 本身：內容改用出題方 GitHub 的解壓檔，見上。

## 授權

官網和 Google Drive 上沒有看到測資的授權聲明。Problem C 出題方 GitHub 的內容是 BSD-3-Clause（`ProblemC/ASU-VDA-Lab_ML-for-IR-drop/LICENSE`）。Problem B case4 取自的 repo 是 MIT。

## 其他檔案

- `MANIFEST.tsv`：官網 28 個 Drive 檔案的名稱、大小、連結、存放位置、SHA-256、核對方式。
- `SHA256SUMS`：這個 repo 每個檔案的 SHA-256；case4 另列合併後的值。用 `sha256sum -c SHA256SUMS` 核對（case4 要先合併）。

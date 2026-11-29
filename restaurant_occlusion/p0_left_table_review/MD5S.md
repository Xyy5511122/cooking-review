# MD5 清单 — p0_left_table_review

生成时间：2026-11-29 16:2x · 生成命令：

```bash
cd restaurant_occlusion/p0_left_table_review && python -c "
import hashlib, os
for f in sorted(os.listdir('.')):
    if f == 'MD5S.md': continue
    print(f, os.path.getsize(f), hashlib.md5(open(f,'rb').read()).hexdigest())
"
```

## 交付物

| 文件 | 大小 (B) | MD5 |
|---|---|---|
| 01_original_scene.png | 2908744 | `77e9a8f1dbd31f08425f540a36b25358` |
| 02_table_occlusion_raw.png | 63978 | `1f0201939b93a438b21ac571514fa362` |
| 03_table_occlusion_defringe.png | 63287 | `7ad6edc9d878a4954f41ff8d8ef9363f` |
| 04_composite_comparison.png | 2562326 | `8db5298323a4bd3bb6cd021d981b5801` |
| 05_detail_comparison.png | 148582 | `e6aa709d8f329990bbc03ad7f4dc649b` |
| 06_alpha_mask.png | 3822 | `af077570075ec6bcbe53ec9f5b6a24c4` |
| 08_stool_check.png | 743022 | `24eed9d41725ee3a765eaff070de1838` |
| 09_composite_C_full.png | 2907611 | `99f927a403d99069c0ffc49dd0e99fd9` |
| P0_左前桌遮挡原型评审报告.md | 7232 | `6b5260ced89a3dd5b96df06199616964` |
| left_front_table_occlusion.png | 3267234 | `1a160935829aa82560d2de01d8b40b4c` |
| left_front_table_occlusion_raw.png | 3266449 | `5ec18501627b504eb566435f5adb3656` |

## 输入素材（Unity 工程 Assets，只读未改）

| 文件 | 大小 (B) | MD5 |
|---|---|---|
| Art/Restaurant_v4/bg/bg_restaurant_empty_catrider_nocat.png | 2903601 | `b49c50e9beb17b0f56871125b1e11d23` |
| Art/Restaurant_v4/skeleton_pilot/office/office_body_back.png | 401036 | `b8a9d29085550765cececbe420f1400e` |
| Art/Restaurant_v4/skeleton_pilot/office/office_stool_front_left.png | 32788 | `96786365380ab40ad2ca39d05b8da6d5` |

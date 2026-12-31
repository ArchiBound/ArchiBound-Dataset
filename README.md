# ArchiBound Dataset

[Download the dataset · v1.0.0](https://github.com/ArchiBound/ArchiBound-Dataset/releases/tag/v1.0.0) | [Modeling Skill](https://github.com/ArchiBound/ArchiBound-Skill)

This collection contains **12,500 generated IFC models** (2,500 each for offices, schools, hospitals, commercial buildings and hotels). It covers 288 building footprints, 2,880 layout variants and 1,250 footprint–storey combinations with ten layouts per combination. The archive contains 5,000 IFC2X3 and 7,500 IFC4 files.

## Download and browse

1. Download **every** `ArchiBound_Dataset_v1.zip.00*` volume from the release into the same folder. Use the SHA-256 values in `SHA256SUMS.txt` to verify each volume. The GitHub **Code** and **Source code** downloads contain documentation only.
2. Open the first volume (`.zip.001`) in 7-Zip and extract the whole archive. On Linux or macOS, you can also run `cat ArchiBound_Dataset_v1.zip.[0-9][0-9][0-9] > dataset.zip` and extract the resulting ZIP64 archive.
3. Open `ArchiBound_Dataset/Model Catalog.html` locally. Keep the extracted folders together so the relative links work.

## Contents

- Offline model catalog with links to the building packages.
- Building footprints in GeoJSON and PNG. Coordinates are local XY in metres. The outlines describe the modeled footprint and are not georeferenced survey data.
- Editable IFC files organized by building, layout and storey count.
- Generated floor plans and 3D previews.
- Per-model validation workbooks. The IFC SHA-256 field refers to the distributed model. Some local directory prefixes have been removed from provenance metadata. Historical checks retain their original scope.

Source drawings, CAD files, separate thermal data tables and internal reports are excluded. The generated designs are research samples. Validation records do not certify construction readiness or complete regulatory compliance.

## 中文说明

本模型库包含办公、学校、医院、商业及旅馆五类公共建筑，每类 2,500 个 IFC 模型。共覆盖 288 个建筑轮廓、2,880 种布局。每组相同轮廓与层数的模型包含 10 种布局，共 1,250 组。

请从上方发布页下载全部编号分卷，放在同一目录中，使用 7-Zip 从 `.zip.001` 开始解压。打开解压目录中的 `Model Catalog.html` 即可离线浏览。请保留完整目录结构。GitHub 的源代码压缩包仅含项目说明。

公开版保留建筑轮廓、生成的 IFC 模型、平面图和三维预览、逐模型核验表以及离线图册，不含原图纸、CAD、单独的热工附件或内部报告。核验记录仅说明相应检查范围内的结果。

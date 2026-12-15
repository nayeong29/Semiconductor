# Wafer Map Viewer (WMS)

A WPF desktop tool that loads a semiconductor inspection result file and shows where defects sit on the wafer.
Built solo as an onboarding project during a software development internship (Apr – Jun 2023).

반도체 검사 결과 파일을 불러와 웨이퍼 위 결함 위치를 보여 주는 WPF 프로그램입니다. 인턴 교육 과제로 혼자 구현했습니다.

## What it does
- Parses the result file into `Lot`, `Wafer`, `Die` and `Defect` models (`Parse.cs`, `Ui.cs`)
- Converts die and defect coordinates from the file into screen pixels and draws the wafer map with `WriteableBitmap`
- Lists die and defect data in `DataGrid` views bound through MVVM (`ViewModels/`)

## Data flow
```
Result file → Parser → Lot / Wafer / Die / Defect models → ViewModel → Wafer map + DataGrid
```

## Tech
C#, .NET, WPF, XAML, MVVM, WriteableBitmapEx

## Run
Open `Semiconductor/Semiconductor.sln` in Visual Studio, build, then choose an inspection result file with the file picker.
No inspection data is included in this repository.

![screenshot](https://github.com/nanna29/Semiconductor/assets/87843494/8eb18261-54f9-4bfa-9942-8c300d513c29)

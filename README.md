# XamDataGrid セルの値に応じて行全体の色を変える

XamDataGrid で、セルの値に応じて行全体の背景色を変えるサンプルです。
`DataRecordCellArea` の `Background` を、`Cells[StockedAmount].Value` にバインドし、値から色を返す `IValueConverter` を指定します。
この `Style` は、`FieldLayoutSettings` の `DataRecordCellAreaStyle` で XamDataGrid に関連付けています。在庫数が 20 未満の行をピンクにします。

詳しい解説は、KB 記事「[XamDataGrid セルの値に応じて行全体の色を変える](https://kb.jp.infragistics.com/?p=1131)」を参照してください。

## ポイント

- [MainWindow.xaml](KB1131_XamDataGrid_ConditionalRecordStyling/MainWindow.xaml): `DataRecordCellArea` を対象にした `Style` を Resources に宣言し、`FieldLayoutSettings.DataRecordCellAreaStyle` に指定しています。
- [StockedAmountToBrushConverter1.cs](KB1131_XamDataGrid_ConditionalRecordStyling/StockedAmountToBrushConverter1.cs): 在庫数から背景色 (20 未満はピンク、それ以外は白) を返す `IValueConverter` です。

## 実行方法

Visual Studio でソリューション `KB1131_XamDataGrid_ConditionalRecordStyling.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.DataPresenter.v19.1`, `InfragisticsWPF4.Editors.v19.1`, `InfragisticsWPF4.v19.1`) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。

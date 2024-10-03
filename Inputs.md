A fresh project is created in Project Plan whenever the application is opened, or an existing project is closed. This is the Project Plan equivalent of a 'clean slate'.

There are two ways to main ways to input data into Project Plan:

1. Enter the data manually via the GUI
1. Open or import data from an existing data file

## Manual Input

When a fresh project is created, the `Activities` tab will appear as empty and the project settings will reset to their default values.

For more details see:

* [[Activities|Activities]]
* [[Resources|Resources]]

## Open Project Plan Files (ZPP)

Project Plan uses simple JSON format files to store its data. These use the extension **.zpp**.

You can open an existing project plan file via the menu bar (`File -> Open...`) or via the keyboard shortcut (`Ctrl+O`).

An example file can be found [here](assets/sample.zpp).

## Import Microsoft Excel Files (XLSX)

Project Plan can also import raw data from an Excel file. The format is similar to the an exported Excel file (see [[Outputs|Outputs]]), but does not require the columns or worksheets that include calculated data.

The easiest way to import an Excel file is to first export one from Project Plan, edit it, and then import the updated file. Any columns or worksheets that are not required for import will just be ignored.

You can import an Excel file via the menu bar (`File -> Import...`).

An example file can be found [here](assets/sample_import.xlsx).

## Import Microsoft Project Files (MPP and XML)

Project Plan can also import activity and resource data from a Microsoft Project file. These use the extension **.mpp** and **.xml**.

You can import a Microsoft Project file via the menu bar (`File -> Import...`).

**Note**: any configuration settings that cannot be garnered from an Microsoft Project file (e.g. arrow graph settings) will reset to default values.

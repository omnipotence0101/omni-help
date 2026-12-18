# A CSV opens in one column in LibreOffice Calc

If a whole row appears in column A, check the separator in the import preview. If `007` turns into `7`, check the column type as well. You can fix both while opening the file, without editing the original.

## Try a small example

[Try the sample in your browser](https://helpbyomni.com/guides/calc-csv/#csv-demo). Keep **Separator** set to **Comma** and switch **ID column type** from **Number** to **Text**. Watch the first ID change from `7` to `007`. The example uses built-in data and needs no upload.

To follow along in Calc, save these three lines in a plain text file named `example.csv`, or follow the same steps with a copy of your own file.

```csv
item_id,product,quantity
007,"Tea, green",2
014,Coffee,1
```

1. In Calc, choose **File → Open** and select the CSV. If Calc usually skips the preview, select **Edit filter settings** in the file picker before clicking **Open**.
2. In **Text Import**, select **Separated by**. For this example, select only **Comma**. Set **String delimiter** to a double quote (`"`). Check that the preview shows three columns and that `Tea, green` stays together.
3. Click the first column in the preview and set **Column type** to **Text**. This keeps the zeros at the start of the item IDs. Click **OK**.

## Check the result

| item_id | product | quantity |
| --- | --- | ---: |
| 007 | Tea, green | 2 |
| 014 | Coffee | 1 |

We checked these sample values with a command-line import in LibreOfficeDev 26.8. The menu steps follow the English Calc documentation. Your version may use different labels.

## If your own file still looks wrong

- **Everything is in column A.** Open a copy in a plain text editor. Look between the field names in the first row. If you see a semicolon or a tab, try that separator instead of **Comma**.
- **An extra column appears.** Look for punctuation within a value. In the example, the quotes around `"Tea, green"` tell Calc to keep that comma inside the product name.
- **The zeros are still missing.** Check the original in a text editor. If it already contains `7`, changing the import type cannot tell you whether the original ID was `7`, `07` or `007`.

[Ask a question](https://github.com/omnipotence0101/omni-help/discussions/new?category=q-a) with a made-up row that shows the same problem. Keep the original file private.

[LibreOffice Help · Opening CSV files](https://help.libreoffice.org/latest/en-US/text/scalc/guide/csv_files.html) · [Text Import settings](https://help.libreoffice.org/latest/en-US/text/shared/00/00000208.html) · [All guides](https://github.com/omnipotence0101/omni-help#guides)

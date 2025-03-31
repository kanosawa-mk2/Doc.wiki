```
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>印刷用ページ</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            counter-reset: page;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            border: 1px solid black;
            padding: 5px;
            text-align: left;
        }

        thead th {
            background-color: #f0f0f0;
        }

        /* 印刷用スタイル */
        @media print {
            @page {
                margin: 20mm;
            }

            body {
                margin: 0;
            }

            /* テーブルのヘッダーを各ページの先頭に繰り返し表示 */
            thead {
                display: table-header-group;
            }

            /* フッターを各ページの下部に繰り返し表示 */
            tfoot {
                display: table-footer-group;
            }

            /* ページ番号の表示 */
            .footer::after {
                content: "Page " counter(page);
                display: block;
                text-align: right;
                margin-top: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="content">
        <table>
            <thead>
                <tr>
                    <th colspan="3">
                        <h1>詳細情報</h1>
                        <p>この部分は各ページにヘッダーとして表示されます。</p>
                    </th>
                </tr>
                <tr>
                    <th>ID</th>
                    <th>名前</th>
                    <th>説明</th>
                </tr>
            </thead>
            <tbody>
                <!-- 100行のデータを表示 (仮のデータ) -->
                <!-- JavaScriptで自動生成 -->
            </tbody>
            <tfoot>
                <tr>
                    <td colspan="3" class="footer"></td>
                </tr>
            </tfoot>
        </table>
    </div>

    <script>
        // JavaScriptでテーブルデータを自動生成
        const tbody = document.querySelector('tbody');
        for (let i = 1; i <= 100; i++) {
            const row = document.createElement('tr');
            row.innerHTML = `
                <td>${i}</td>
                <td>名前 ${i}</td>
                <td>説明 ${i}</td>
            `;
            tbody.appendChild(row);
        }
    </script>
</body>
</html>
```
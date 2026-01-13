# Step-by-Step Guide: Appsmith CRM Dashboard

Follow these steps to build your candidate tracking dashboard in Appsmith.

## 1. Set Up the Data Source
1.  Open [Appsmith](https://app.appsmith.com/).
2.  Create a new application or open an existing one.
3.  On the left sidebar, click **Datasources** > **(+) New Datasource**.
4.  **Option A (Easiest)**: Select **Mock Database**. Choose the `users` (Postgres) datasource.
5.  **Option B (Custom Data)**: Create a **Google Sheet** or use the JSON data I provided in [candidates.json](file:///Users/subashzara/.gemini/antigravity/brain/a4b94113-7911-474e-9024-94a1a00dc498/candidates.json) by pasting it into a **JSON Form** widget or using a REST API (like [Mocki.io](https://mocki.io/)).

## 2. Create the Candidate Table
1.  Drag a **Table** widget onto the canvas.
2.  In the property pane on the right, rename it to `CandidateTable`.
3.  If using the Mock DB, create a query:
    ```sql
    SELECT * FROM users LIMIT 10;
    ```
4.  Bind it to the table: `{{Query1.data}}`.

## 3. Add Dynamic Filters (The WOW Factor)
1.  **Search Bar**: Drag an **Input** widget above the table. Name it `SearchInput`. Set the placeholder to "Search by name...".
2.  **Status Filter**: Drag a **Select** widget. Name it `StatusFilter`. 
    - **Options**: `{{['Applied', 'Interviewing', 'Offered', 'Rejected'].map(s => ({label: s, value: s}))}}`
3.  **Update the Table Query**:
    Modify your query to use the filter values:
    ```sql
    SELECT * FROM users 
    WHERE name ILIKE {{'%' + SearchInput.text + '%'}}
    AND ({{StatusFilter.selectedOptionValue}} = '' OR status = {{StatusFilter.selectedOptionValue}})
    LIMIT 20;
    ```

## 4. Candidate Details (Detail View)
1.  Drag a **Container** to the right of the table.
2.  Inside, add **Text** widgets to display details:
    - Name: `{{CandidateTable.selectedRow.name}}`
    - Email: `{{CandidateTable.selectedRow.email}}`
    - Status: `{{CandidateTable.selectedRow.status}}`

## 5. Visual Flourish
- Add a **Stat Box** widget at the top to show `Total Candidates: {{CandidateTable.tableData.length}}`.
- Use a **Button** in the table row to "Open Resume" with a link: `{{currentView.resume_url}}`.

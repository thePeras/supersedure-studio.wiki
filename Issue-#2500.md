# Issue & Requirements

Issue [#2500](https://github.com/beekeeper-studio/beekeeper-studio/issues/2500) describes a bug related between tab updates.

When two table tabs are open and a foreign or primary key is created, the second tab fails to insert a column icon after the **"Refresh Table"** action.

Hopefully, the reporter leaves us the steps to reproduce the bug.

**Steps to reproduce the behavior:**
- Connect to a database with at least one table
- In the left sidebar, right click on a table
- Click on "View Data"
- Open a new tab
- Add a foreign key through SQL script on the same table opened
- Return to the previous tab
- Click on "Refresh Table" in the bottom right corner
- The column that was just updated not display the foreign key icon

Expected behavior: The column that was just updated display the foreign key icon

This issue may not depend on the operating system, but the reporter also leaves his versions:

- OS: Windows 11
- App Version: 4.6.8
- Database Technology: Postgres 14.10

**Here are the screenshots of the relevant steps:**

<img width="500" alt="1" src="https://github.com/user-attachments/assets/f5cd95c4-a7ac-4391-9b14-a134b771c7ee" />
<img width="500" alt="2" src="https://github.com/user-attachments/assets/f2ca977b-a6a0-46d9-b7b1-a9eae05cd4e8" />
<img width="500" alt="3" src="https://github.com/user-attachments/assets/427db34d-a5ba-44aa-827f-baac88cc60bb" />
<img width="500" alt="4" src="https://github.com/user-attachments/assets/e76f0fd7-9e9f-474b-a686-ccff282dfe3d" />

**Expected Behavior (with a yellow key icon close to `my_key`):**

<img width="1000" alt="5" src="https://github.com/user-attachments/assets/82fd4129-b864-4390-b192-ca2b61e0068e" />

# Source Code Files

The files related to the issue are:

- **TabQueryEditor.vue** – A Vue.js component for the Query Tab, where the SQL query is written and executed.
- **TableTable.vue** – A Vue.js component for viewing table data with pagination, filtering, and various actions, such as exporting SQL and updating cell data.
- **store/index.ts** – A Vuex state management file that defines essential states and exposes methods for actions.
- **common/tabulator.ts** – Defines a utility function named `tabulatorForTableData` to create a **Tabulator.js** instance. **Tabulator.js** is a JavaScript library for building interactive tables with features like sorting, filtering, pagination, and editing.

# Design of the fix

A deep understanding of the current code was needed in order to solve the issue in the best way possible. To be honest, the code seems too complex and disorganized, but with time, things became clear. Because it uses Vue, it's important to understand how Vue works, including rendering methods, view updates, and the state mechanism in use. It turns out this project uses Vuex state management, where a folder called `store` with an `index.ts` file defines all the states and exposes important methods.

I drew a sequence diagram to explain the process before the fix and where it fails.

<img width="1000" src="https://github.com/user-attachments/assets/dbaa2a16-d9c0-4b81-9f51-52c9213799f3" />


In yellow are the two main Vue components: a tab for writing and executing SQL queries (**QueryTab**) and another tab for viewing the data (**TableTable**). In orange are data storage elements, where **Store** is a global storage that app components can consume, and **TableTableLocal State** holds data that exists only within the **TableTable** component.

**Tabulator** is represented in blue because it is an instance of a component from an external library and works differently from Vue components.

The `initialize()` Vue method is executed when visiting the page for the first time.

As we can see, when visiting a certain table, it loads its primary and foreign keys into the component state and creates the **Tabulator**. `tableColumns` is the render method that specifies how the columns should be rendered, as well as the header row with the appropriate icons based on the predefined local state.

When running an SQL query in the **QueryTab**, it checks if a table has changed, and if so, it updates the tables in the global **Store** via an `updateTables` dispatch.

Clicking the refresh button on a table forces **Tabulator** to re-render with the updated data.

There are two problems contributing to the identified bug:

1. After **TableTable** instantiation and setting the keys in its local state, there is no point where we check for key updates to update the local state.
2. The `replaceData()` method only updates the table data and not the header row.

To fix the first problem, **TableTable** needs to watch for table updates, detect state changes triggered by the `updateTables()` method, and update its local key variables accordingly.

Fixing the second problem is simple as just updatinf **Tabulator** columns using the `setColumns()` method.

# Fix Source Code

`TableTable.vue`
```jsx
tables: {
  deep: true,
  async handler(newTables, _) {
    const updatedTable = newTables.find((t) => t.name === this.table.name && t.schema === this.table.schema);
    if (updatedTable) {
      this.rawTableKeys = await this.connection.getTableKeys(updatedTable.name, updatedTable.schema);
    }
  },
},
```

This updates the variable rawTableKeys when there are changes to the tables state. It is important to note that this also checks if the current table exists in newTables, as no action is needed when a table is dropped.

`TableTable.vue`
```jsx
async refreshTable() {
  if (!this.tabulator) return;

  log.debug('refreshing table')
  const page = this.tabulator.getPage()
  await this.tabulator.setColumns(this.tableColumns) // Added Line
  await this.tabulator.replaceData()
  this.tabulator.setPage(page)
  if (!this.active) this.forceRedraw = true
},
```
setColumns() updates the Tabulator view using the already updated local keys.

# Pull Request

Proposed fix submitted in the [#2928](https://github.com/beekeeper-studio/beekeeper-studio/pull/2928) PR on 24th March.
Changes were requested two days after and solve on 30th March.
The Pull Request was successful approved and merged on 2nd April ✅.
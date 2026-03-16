# table-view
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

A simple table viewer component for displaying CSV data on the web.

## Features
- Displays data from a CSV file in a table format
- Supports sorting columns by clicking on the column headers
- Allows filtering data by keyword and date range
- Paginates the table to display a limited number of rows at a time
- Provides options to customize the table appearance and behavior

## Usage
To use the `table-view` component, you need to include the `table-view.js` file in your HTML file and create a `<table-view>` element with the appropriate attributes:

```html
<table-view src="./company2.csv" sortkey=moddate sortkey=corporateID sortdesc></table-view>
```

The `src` attribute specifies the URL of the CSV file to be displayed. The `sortkey` attribute sets the initial sort key, and the `sortdesc` attribute sets the sort order to descending.

You can also customize the table behavior by passing options to the `TableView` constructor:

```javascript
const opts = {
  appendHeader: () => { /* custom header */ },
  appendColumn: (data) => { /* custom column */ },
};
const tableView = new TableView(data, opts);
```

## Data / API
The `table-view` component uses the following libraries and APIs:

- `stdcomp.js`: for creating standard UI components
- `CSV.js`: for parsing and working with CSV data
- `DateTime.js`: for handling date and time operations
- `input-date.js`: for providing a date input field
- `mojikiban/indexOfIgnoreZenHan.js`: for performing case-insensitive string matching

## License
This project is licensed under the [MIT License](LICENSE).

This is old code, could be useful, for displaying all columns in a table from an array of items.

```js
const header = data && data.length > 0 ? Object.keys(data[0]) : [];

<table className="text-sm">
                        <thead>
                            <tr>
                                {header.map((item, key) => (
                                    <th key={key}>{item}</th>
                                ))}
                            </tr>
                        </thead>
                        <tbody>
                            {data && data.length > 0 ? (
                                data.map((rec, idx) => {
                                    return (
                                        <tr key={idx}>
                                            {
                                                Object.values(rec).map(
                                                    (val, key) => <td key={key}>{val}</td>
                                                )
                                            }
                                        </tr>
                                    );
                                }
                                )
                            ) : <tr><td>No CSV data available</td></tr>}
                        </tbody>
                    </table>
```
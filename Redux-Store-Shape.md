```
store = {
    session: {},
    notebooks: {
        notebookId: {
            ...notebookData,
            notes: {...normalizedNotes}
        },
        optionalOrderedList: []
    }
}
```
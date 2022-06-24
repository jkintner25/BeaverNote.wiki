```
store = {
    session: {},
    notebooks: {
        // note that evernote allows you to create notes without manually putting it in a notebook. Setup a default notebook for this. 
        notebookId: {
            ...notebookData,
            notes: {...normalizedNotes}
        },
        optionalOrderedList: []
    }
}
```
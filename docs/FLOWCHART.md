# Shared Bookmark — Application Flowchart

## Full App Flow

```mermaid
flowchart TD
    A([User opens app]) --> B[populateUsers]
    B --> C[Render user dropdown users 1–5]
    C --> D{User selectsa user}

    D --> E[getData userIdfrom localStorage]
    E --> F[sortReverseChronologicalbookmarks]
    F --> G[renderBookmarksto DOM]

    G --> H{User action?}

    H -->|Like| I[incrementLikebookmarks, id]
    I --> J[setData userId, bookmarks]
    J --> G

    H -->|Copy URL| K[navigator.clipboardwriteText url]

    H -->|Submit form| L[createBookmarkurl, title, desc]
    L --> M[getData + push+ setData]
    M --> G

    H -->|Switch user| D
```

## Add Bookmark Flow (detail)

```mermaid
flowchart LR
    A([Form submit]) --> B[createBookmark url, title, desc]
    B --> C{Returns bookmark object}
    C --> D[id: UUIDtitle: stringurl: stringdescription: stringcreatedAt: ISO stringlikes: 0]
    D --> E[getData userId]
    E --> F[push new bookmark]
    F --> G[setData userId, updated array]
    G --> H[renderBookmarks]
```

## Architecture Layers

```
+---------------------------+
|          UI Layer         |  index.html + script.js
|  render, events, DOM ops  |
+---------------------------+
            |
+---------------------------+
|       Logic Layer         |  bookmarks.js
|  createBookmark           |
|  sortReverseChronological |
|  incrementLike            |
+---------------------------+
            |
+---------------------------+
|      Storage Layer        |  storage.js
|  getData / setData        |
|  localStorage             |
+---------------------------+
```

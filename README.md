# GRDB-vec

A Swift package that combines [GRDB](https://github.com/groue/GRDB.swift) with the [sqlite-vec](https://github.com/asg017/sqlite-vec) vector search extension, enabling vector similarity search capabilities in SQLite for macOS applications.

## Features

- **Vector Search**: Full KNN (k-nearest neighbors) similarity search
- **Distance Functions**: L2 (Euclidean), L1 (Manhattan), Cosine, and Hamming distances
- **Vector Quantization**: Support for int8 and binary quantized vectors
- **Full-Text Search**: FTS5 enabled for text search capabilities
- **Numpy Integration**: Read numpy array files directly
- **Universal Binary**: Supports both Apple Silicon (arm64) and Intel (x86_64)

## Requirements

- macOS 10.15+
- Swift 6.1+

## Installation

Add the package to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/your-username/GRDB-vec.git", from: "1.0.0")
]
```

Then add both targets to your target dependencies:

```swift
.target(
    name: "YourTarget",
    dependencies: [
        .product(name: "GRDB", package: "GRDB-vec"),
        .product(name: "SQLiteExtensions", package: "GRDB-vec")
    ]
)
```

## Usage

### Initialization

Import both modules and initialize the sqlite-vec extension:

```swift
import GRDB
import SQLiteExtensions

// Initialize sqlite-vec extension (call once at app startup)
initialize_sqlite3_extensions()

// Create a database connection
let dbQueue = try DatabaseQueue()
```

### Creating a Vector Table

```swift
try dbQueue.write { db in
    try db.execute(sql: """
        CREATE VIRTUAL TABLE embeddings USING vec0(
            id INTEGER PRIMARY KEY,
            embedding FLOAT[384]
        )
        """)
}
```

### Inserting Vectors

```swift
try dbQueue.write { db in
    let vector: [Float] = [0.1, 0.2, 0.3, /* ... 384 dimensions */]
    try db.execute(
        sql: "INSERT INTO embeddings(id, embedding) VALUES (?, ?)",
        arguments: [1, vector.withUnsafeBytes { Data($0) }]
    )
}
```

### KNN Search

```swift
try dbQueue.read { db in
    let queryVector: [Float] = [0.15, 0.25, 0.35, /* ... */]
    let rows = try Row.fetchAll(db, sql: """
        SELECT id, distance
        FROM embeddings
        WHERE embedding MATCH ?
        ORDER BY distance
        LIMIT 10
        """, arguments: [queryVector.withUnsafeBytes { Data($0) }])

    for row in rows {
        print("ID: \(row["id"]), Distance: \(row["distance"])")
    }
}
```

### Distance Functions

```swift
// Cosine distance
try db.execute(sql: "SELECT vec_distance_cosine(?, ?)", arguments: [vec1, vec2])

// L2 (Euclidean) distance
try db.execute(sql: "SELECT vec_distance_l2(?, ?)", arguments: [vec1, vec2])

// L1 (Manhattan) distance
try db.execute(sql: "SELECT vec_distance_l1(?, ?)", arguments: [vec1, vec2])

// Hamming distance
try db.execute(sql: "SELECT vec_distance_hamming(?, ?)", arguments: [vec1, vec2])
```

### Vector Utility Functions

```swift
// Get vector length (dimensions)
try db.execute(sql: "SELECT vec_length(?)", arguments: [vector])

// Normalize a vector
try db.execute(sql: "SELECT vec_normalize(?)", arguments: [vector])

// Convert to JSON
try db.execute(sql: "SELECT vec_to_json(?)", arguments: [vector])

// Vector arithmetic
try db.execute(sql: "SELECT vec_add(?, ?)", arguments: [vec1, vec2])
try db.execute(sql: "SELECT vec_sub(?, ?)", arguments: [vec1, vec2])

// Quantization
try db.execute(sql: "SELECT vec_quantize_int8(?)", arguments: [vector])
try db.execute(sql: "SELECT vec_quantize_binary(?)", arguments: [vector])
```

## Versions

| Component   | Version |
|-------------|---------|
| GRDB        | 7.4.1   |
| sqlite-vec  | 0.1.6   |

## Building

The binary GRDB framework is built using the instructions from [GRDBCustomSQLiteBuild](https://github.com/SwiftedMind/GRDBCustomSQLiteBuild) with the following SQLite compile-time options enabled:

- `SQLITE_ENABLE_FTS5` - Full-Text Search 5
- `SQLITE_ENABLE_SNAPSHOT` - Point-in-time recovery snapshots

## Credits

- [GRDB.swift](https://github.com/groue/GRDB.swift) by Gwendal Roué
- [sqlite-vec](https://github.com/asg017/sqlite-vec) by Alex Garcia
- [GRDBCustomSQLiteBuild](https://github.com/SwiftedMind/GRDBCustomSQLiteBuild) by Dennis Parussini

## License

This package combines components with their respective licenses:
- GRDB is released under the MIT License
- sqlite-vec is released under the MIT License

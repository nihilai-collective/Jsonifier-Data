# Jsonifier-Data

The ground-truth JSON inputs for [Jsonifier](https://github.com/nihilai-collective/Jsonifier)'s unit tests and [Json-Performance](https://github.com/nihilai-collective/Json-Performance)'s benchmarks, kept in one place with every duplicate removed.

## Using It

Pin it to a specific commit so tests and benchmarks always read the same bytes.

### As a submodule

```sh
git submodule add https://github.com/nihilai-collective/Jsonifier-Data.git Jsonifier-Data
git -C Jsonifier-Data checkout <commit-hash>
git add Jsonifier-Data
git commit -m "Pin Jsonifier-Data to <commit-hash>"
```

The last two commands record the pinned commit in your repository. Without them, the submodule pointer stays at whatever commit was checked out when it was added.

A plain `git clone` of your repository leaves the submodule folder empty. Fill it in after cloning:

```sh
git submodule update --init
```

Or clone with `git clone --recurse-submodules` to do both at once.

To move to a newer commit later:

```sh
git -C Jsonifier-Data fetch
git -C Jsonifier-Data checkout <new-commit-hash>
git add Jsonifier-Data
git commit -m "Bump Jsonifier-Data to <new-commit-hash>"
```

### With CMake

```cmake
include(FetchContent)
FetchContent_Declare(
	jsonifier_data
	GIT_REPOSITORY https://github.com/nihilai-collective/Jsonifier-Data.git
	GIT_TAG <commit-hash>
)
FetchContent_MakeAvailable(jsonifier_data)
```

This repository has no `CMakeLists.txt`, so `FetchContent_MakeAvailable` only downloads it and adds no targets. Use `jsonifier_data_SOURCE_DIR` to locate the files:

```cmake
target_compile_definitions(my_tests PRIVATE
	JSONIFIER_DATA_DIR="${jsonifier_data_SOURCE_DIR}"
)
```

### Filenames

Many filenames contain spaces and parentheses (for example `Canada Test (Minified).json`). Quote paths in shell scripts and CMake, and percent-encode them in URLs.

## Layout

| Folder | Contents |
| --- | --- |
| `corpus-files/` | Benchmark documents, streaming-only files, single-type tests and the minify and prettify inputs (see below). |
| `corpus-files/package_json/` | Real-world `package.json` files for the package.json parsing benchmarks. `Sources.md` lists where each one came from and its license. |
| `unit-tests/fast_float_corpus/` | Plain-text (not JSON) number lists for float parsing, one value per line: `canada.txt` (full-precision coordinates), `canada_short.txt` (the same coordinates at two decimals), `mesh.txt` (mesh vertex data) and `contrived.txt` (edge cases around 2^53, the largest double, the smallest subnormal, and mantissas hundreds of digits long). |
| `unit-tests/JSONTestSuite/test_parsing/` | The JSONTestSuite parsing cases: `y_` must parse, `n_` must fail, `i_` is implementation defined. |
| `unit-tests/jsonchecker/pass/`, `unit-tests/jsonchecker/fail/` | The json.org JSON_checker conformance cases. |
| `unit-tests/round_trip/` | Minified documents that must serialize back to identical bytes after parsing. |
| `unit-tests/json/` | Inputs for the minify, prettify and validate unit tests. |

### Benchmark documents in `corpus-files/`

| Document | Description | What it stresses |
| --- | --- | --- |
| Apache Builds | The Jenkins remote API listing for the Apache build server: node details plus one entry per job with its name, URL and status color. | Many small, identically shaped objects full of short strings. |
| Canada | A GeoJSON `FeatureCollection` holding the outline of Canada as polygon rings of longitude and latitude pairs. | Floating-point parsing; almost the whole document is numbers in tiny nested arrays. |
| CitmCatalog | A ticketing catalog for a performing arts venue: events, performances, seat categories, prices, and lookup tables of names keyed by numeric IDs. | Object-heavy structure, numeric string keys, and many nulls and small integers. |
| Discord | A Discord guild (server) object from the Discord API, with its roles, emojis, stickers and feature flags. | Mixed real-world API data: snowflake IDs stored as strings, nulls and nested arrays of objects. |
| Github Events | A page of 30 events from the GitHub public events API, with actors, repositories and payloads that differ by event type. | Heterogeneous objects, URLs and timestamps. |
| Google Maps Response | A Google Maps Distance Matrix API response: origin and destination addresses plus a grid of distance and duration elements. | Small, regular nested objects with a mix of strings and integers. |
| Instruments | A tracker music module: instruments with their volume, panning and pitch envelopes, samples, the order list and the note patterns. | Deeply nested objects of small integers, booleans and nulls. |
| Marine IK | A three.js JSON scene export of a rigged marine model, with geometry buffers, materials, the scene object tree and an animation clip. | Large arrays of floats and integers alongside nested scene objects. |
| Mesh | The vertex buffers of a skinned 3D mesh: positions, normals, texture coordinates, colors, bone influences and triangle indices. | Very long flat arrays of floats and integers, with almost no structure. |
| Semantic Scholar | 5000 paper records from the Semantic Scholar open research corpus: titles, abstracts, authors, venues, fields of study and citation ID lists. | Long Unicode text and long arrays of ID strings in large, identically shaped records. |
| Twitter | A Twitter search API response of 100 statuses, each with its user, entities and metadata. | Unicode text in many scripts, 64-bit IDs and deeply nested optional fields. |
| Update Center | The Jenkins update center metadata: the core release, 654 plugins keyed by name with their dependencies and developers, and the signing certificates. | A large map keyed by names, base64 strings and URLs. |

Each comes in some or all of these variants:

- **Minified**: the document with no whitespace.
- **Prettified**: the same document indented by two spaces.
- **Small**: every array (and every map keyed by IDs or names) cut to its first few entries, so the minified document fits within 5 KiB. It also comes in Minified and Prettified forms.
- **Stream**: the document's main record collection, one minified record each, joined by commas (Comma-Separated) or one per line (NDJSON).

Canada, Discord, Github Events, Marine IK and Mesh have no Stream variant. See [Where the files come from](#where-the-files-come-from) for the source of each document.

### Streaming-only files in `corpus-files/`

These are used only by the streaming benchmarks and have no Minified, Prettified or Small forms:

- **Amazon Cellphones**: `Amazon Cellphones Test (NDJSON).ndjson`, the `amazon_cellphones.ndjson` file from [simdjson-data](https://github.com/simdjson/simdjson-data). It has 793 lines, each a 9-element array; the first line holds the column names. It comes as NDJSON only.
- **Stream Formats**: 64 generated records with `id`, `name`, `payload` and `flag` fields, in a Small version (16-byte payloads) and a Large version (4096-byte payloads). Each comes as Comma-Separated and NDJSON.

### Single-type tests in `corpus-files/`

Bool, Double, Int64, Uint64 and String. Each file holds 100,000 separate JSON values, one per line between `[START]` and `[END]` tags. A benchmark parses every value as its own document.

The values are real ones, sampled from the other files in this folder:

1. We read every benchmark document, Amazon Cellphones and the `package.json` files. Copies of the same data are skipped: the Prettified, Small and Stream variants and the minify and prettify inputs. So are the generated Stream Formats files.
2. We collected every boolean, number and string value, leaving out object keys. Numbers with a decimal point or an exponent went to Double, and the rest to Int64 and Uint64 wherever they fit the type's range.
3. Repeated numbers and strings were kept once. Booleans kept their repeats, so the mix of `true` and `false` matches the documents.
4. We picked 100,000 values per type at random with a fixed seed and shuffled them. Double and String had enough different values to never repeat one. Bool, Int64 and Uint64 did not, so their values repeat evenly to fill the file.

The values keep the exact text they had in the source documents.

### Minify and prettify inputs in `corpus-files/`

- **Minify**: `Minify Test.json`, a prettified document to be minified.
- **Prettify**: `Prettify Test.json`, a minified document to be prettified.

### Where the files come from

Every benchmark document except Discord comes from the [simdjson-data](https://github.com/simdjson/simdjson-data) repository, and so do Amazon Cellphones, the minify and prettify inputs, and the JSONTestSuite and JSON_checker cases. The Minified, Prettified, Small and Stream variants are derived from those source documents.

These files do not come from simdjson-data:

- The Discord documents.
- The `package.json` files (see `corpus-files/package_json/Sources.md`).
- The generated Stream Formats files.
- The single-type tests, which are sampled from the other files (see [Single-type tests](#single-type-tests-in-corpus-files)).
- The number lists in `unit-tests/fast_float_corpus/`.
- The documents in `unit-tests/round_trip/`.

### Round-trip expectations

Files in `unit-tests/round_trip/` that contain floating-point numbers only round-trip byte for byte if the serializer meets both of these conditions:

- **Digits**: it writes the shortest digits that parse back to the same double. A serializer that uses a fixed precision will fail.
- **Notation**: it writes those digits in the same form as the file. `100000` and `1e5` are the same value with the same shortest digits, but different bytes. These files expect `0.0` and `-0.0` rather than `0` and `-0`, and exponents without a plus sign (`1.7976931348623157e308`, not `1.7976931348623157e+308`).

A serializer that misses either one will fail these files even if every value is correct.

## Duplicates and `aliases.json`

Every data file here is byte-unique. Where two old paths held identical bytes, only one file is kept, and `aliases.json` maps each dropped path to the file that replaced it:

```json
"unit-tests/json/Canada Test (Minified).json": "corpus-files/Canada Test (Minified).json"
```

To load a file by an old path, check `aliases.json` first and fall back to the path itself.

Rules for aliases:

- Aliases are permanent. An entry is never removed once published, so old paths keep resolving at every later commit.
- Every alias points directly at a file that exists. An alias never points at another alias, so a single lookup is always enough.
- If a kept file is renamed or moved, every alias that points at it is updated in the same commit, and its old path is added as a new alias.

## License

See [License](License.md). The third-party datasets (JSONTestSuite, JSON_checker, the fast_float corpus, the classic benchmark documents and the collected `package.json` files) remain under their original authors' terms. The license of each `package.json` file is listed in `corpus-files/package_json/Sources.md`.
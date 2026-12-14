# String access and counting operations

Deferred · [OPEN-STRING-001](../../../../specification/appendices/open-items.md#open-string-001--string-access-and-counting-operations) · [Grouped review](../README.md)

Semantic `str` is established. The general access and counting API is deferred independently of the accepted bridge codecs.

## Independent decisions

| Decision | Kind | Question for review | Current baseline | Gain if accepted |
| --- | --- | --- | --- | --- |
| `STRING-001-01` | Capability | Iterate Unicode scalars | The compiler traverses scalars for a registered codec. Semantic code cannot invoke that traversal directly. | Process text incrementally without selecting an encoding. |
| `STRING-001-02` | Library | Count scalars | A custom encoding can record a running count in its result across a bridge. | Obtain the count directly without a custom codec or public iterator. |
| `STRING-001-03` | Library | Select a scalar by position | A codec can collect scalars into an explicit representation for lookup. | Return a single scalar with defined bounds behavior. |
| `STRING-001-04` | Library | Slice at scalar boundaries | A registered encoding can support processing and decoding a selected complete subsequence. | Return text without making callers manage encoded storage. |
| `STRING-001-05` | Library | Iterate graphemes | A library could segment decoded scalars using its own Unicode data. The baseline supplies no segmentation rules. | Traverse user-perceived characters under a specified segmentation policy. |
| `STRING-001-06` | Library | Count graphemes | A custom segmenter can accumulate a count. Scalar count differs for combining sequences. | Expose a portable measure without exposing an iterator. |
| `STRING-001-07` | Library | Select a grapheme by position | Custom segmentation can locate the requested cluster. | Return a complete cluster under a defined boundary policy. |
| `STRING-001-08` | Library | Slice at grapheme boundaries | Library segmentation can locate both endpoints. | Avoid splitting a cluster. |
| `STRING-001-09` | Library | Count bytes in one explicit encoding | Encode through the bridge and track payload length. Object byte size can include unrelated storage. | Offer a direct size query with defined conversion failures. |
| `STRING-001-10` | Library | Iterate encoded bytes | A library can expose the payload of its encoded value for traversal. | Avoid requiring callers to materialize the whole payload. |
| `STRING-001-11` | Library | Read one encoded byte | Index an accessible encoded array after conversion. | Avoid an explicit intermediate object at the call site. |
| `STRING-001-12` | Library | Extract an encoded byte range | Copy a range from explicit encoded storage. It may contain malformed text. | Return bytes without asserting they form a string. |
| `STRING-001-13` | Syntax | Choose a default for plain indexing | Plain string indexing is deliberately unavailable. | Shorten one explicitly chosen selection rule at the cost of hiding its unit. |
| `STRING-001-14` | Syntax | Choose a default length unit | No implicit length unit exists. | Shorten one measurement at the cost of hiding its unit. |

Use a base letter followed by a combining accent to distinguish scalar and grapheme counts. For valid scalar text, counting code points needs no second traversal policy. Specify units, bounds and errors with each operation. No random-access cost guarantee follows. See [registered text conversion](../../../../specification/11-representation-dialect-and-bridge.md#textencoding-protocol-signatures-and-execution).

[SPEC-05 · strings](../../../../specification/05-types-and-static-semantics.md#strings)

# Fox Book Lab

Original synthetic fixtures for reader interoperability tests. Catalog format fox-catalog-v1.2. Use the repository address, branch `main` and path `catalog.json`. All media paths are relative to their book manifest. The illustrations are geometry-based test cards. Speech is generated with eSpeak NG. Timing and vocabulary boxes are intended for UI tests.

A has pictures only. B has a whole track for manual page turns. C has a whole track with page timestamps. D has page narration, guided audio, word regions and a question. In Boats D only odd pages have guides.

| Product | Series | Level | Book | Pages | Audio |
| --- | --- | --- | --- | ---: | --- |
| Sky Club | First Words | A | [My First Kites](books/kite-a/book.json) | 4 | silent |
| Sky Club | First Words | B | [Look at the Kites](books/kite-b/book.json) | 6 | unaligned |
| Sky Club | Read Along | C | [Count the Kites](books/kite-c/book.json) | 8 | full |
| Sky Club | Read Along | D | [A Day with Kites](books/kite-d/book.json) | 12 | per_page |
| Harbor Club | First Words | A | [My First Boats](books/boat-a/book.json) | 4 | silent |
| Harbor Club | First Words | B | [Look at the Boats](books/boat-b/book.json) | 6 | unaligned |
| Harbor Club | Read Along | C | [Count the Boats](books/boat-c/book.json) | 8 | full |
| Harbor Club | Read Along | D | [A Day with Boats](books/boat-d/book.json) | 16 | per_page |
| Garden Club | First Words | A | [My First Flowers](books/flower-a/book.json) | 4 | silent |
| Garden Club | First Words | B | [Look at the Flowers](books/flower-b/book.json) | 6 | unaligned |
| Garden Club | Read Along | C | [Count the Flowers](books/flower-c/book.json) | 8 | full |
| Garden Club | Read Along | D | [A Day with Flowers](books/flower-d/book.json) | 24 | per_page |

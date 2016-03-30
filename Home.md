* BMP.gzip: uncompressed BMP + gzip -9
* BMP.7z: uncompressed BMP + 7-zip ultra
* XOR+CEC: XOR transform, CEC output (`TimwiCecXor`)
* Alpha: Predictive encoding outputting a difference, RLE + arithmetic coding output (`I4cAlpha`)
* Bravo: Predictive encoding outputting via XOR, RLE + arithmetic coding output (`I4cBravo`)
* Delta: Predictive encoding outputting via XOR, improved RLE + arithmetic coding output (`I4cDelta`)
* Pred+CEC: Predictive transform outputting via XOR, CEC output (`TimwiCecPredictive`)
* Foxtrot: Weighted prediction + advanced hash table for past pixels, CEC output (`I4cFoxtrot`)

| Encoder | Total | PNG improvement |
| --- | --- | --- | --- |
| PNG | 297,111 | 1.00x |
| BMP.gzip | 286,877 | 1.04x |
| BMP.7z | 228,835 | 1.30x |
| XOR+CEC | 218,674 | 1.36x |
| Alpha | 198,530 | 1.50x |
| Bravo | 178,142 | 1.67x |
| Delta | 175,259 | 1.70x |
| Pred+CEC | 148,438 | 2.00x |
| Foxtrot | 122,823 | 2.42x |

| Encoder | scr0 | scr1 | scr2 | scr3 | scr4 | scr5 | scr6 | scr7 | scr8 | scr9 | scrA |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PNG | 18,535 | 26,252 | 35,684 | 22,817 | 30,082 | 35,998 | 27,709 | 25,809 | 30,854 | 878 | 42,493 |
| BMP.gzip | 17,718 | 25,221 | 34,569 | 21,851 | 28,898 | 34,874 | 26,596 | 25,247 | 29,781 | 455 | 41,667 |
| BMP.7z | 15,856 | 18,661 | 28,059 | 16,571 | 21,511 | 28,226 | 21,262 | 21,228 | 22,388 | 435 | 34,638 |
| XOR+CEC | 11,382 | 19,688 | 24,396 | 14,709 | 30,657 | 25,203 | 18,911 | 19,331 | 26,238 | 126 | 28,033 |
| Alpha | 17,596 | 13,548 | 22,382 | 13,481 | 16,313 | 21,961 | 16,446 | 22,482 | 19,378 | 1,046 | 33,897 |
| Bravo | 14,525 | 11,867 | 20,796 | 12,036 | 15,533 | 19,843 | 14,935 | 20,649 | 18,469 | 1,045 | 28,444 |
| Delta | 14,532 | 11,498 | 20,579 | 11,659 | 15,108 | 19,612 | 14,608 | 20,499 | 18,185 | 304 | 28,675
| Pred+CEC | 11,326 | 10,335 | 17,868 | 10,184 | 12,762 | 17,165 | 12,931 | 16,961 | 15,457 | 123 | 23,326 |
| Foxtrot | 10,414 | 7,737 | 14,958 | 7,759 | 9,077 | 14,061 | 10,415 | 14,675 | 12,591 | 126 | 21,010 |

# 《醫學玄旨》上下卷（鷲崎順承，千葉大學附屬圖書館亥鼻分館，國書 300055451） / Igaku genshi — Pulse Diagnosis and Medical Diagrams in Edo Japan (1728)

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25432088)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《醫學玄旨》是享保十三年（1728）在江戶刊行的漢文醫書。鷲崎順承從診脈時的寸口談起，借圖說明臟腑、陰陽與五行的關係。下卷把月份、地支與卦象排在同一圓圖中。千葉大學所藏上下兩冊，可用來研究江戶醫家如何讀解中國醫書，以及圖式和訓點如何引導閱讀。

兩冊 69 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Igaku genshi is a two-volume medical work printed in Edo in 1728. It opens with a discussion of the wrist pulse and uses diagrams to relate the organs to yin, yang and the five phases. In the second volume a circular chart aligns months, earthly branches and hexagrams. The copy at Chiba University preserves small reading marks that show how readers in Japan were guided through a text in literary Chinese.

All 69 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300055451-igaku-genshi/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25431504) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055451) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055451/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055451-igaku-genshi)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 上冊 002–032。003 右扉頁，013 左起目錄，016 左起卷上。031 右末「中」字之後左面無字，032 為封底，未推補。063 右面第六欄初錄漏列，覆核本按原圖補回，後續欄號順延。changes.json 的 column 是覆核本欄號，baseColumn 是初錄欄號，缺欄為 null。019、021、023 的圖請循頁首連結與原件對讀。
- 下冊 033–069。034 左起卷下，035 左的圓圖分圈層，036–038 有圖說。064 左起跋，068 右見刊記。版心、藏印和透印另記在幅註。
- [圖文索引](diagrams.tsv)列圖所在的幅面、同面文字及原圖連結，保留圖說與正文的鄰接關係。圖內分組用於定位，圖形的排列以原件為準。

〖 〗標暫讀，□ 為缺字。逐欄本以〔 〕收小字、訓點、返點與連讀線，｜分隔雙行，丨表示連讀線。閱讀本略去訓點及返點，篇題下的小字序號用圓括號，圖中分組以全形空格區隔。保留原見句讀，不加現代標點。 共 1057 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The first volume spans frames 002–032 and the second 033–069. See [diagrams.tsv](diagrams.tsv) for text on illustrated sides. Frame 031 ends on the right with 中. The facing side is blank and 032 is the back cover. Frame 063 lacks the sixth right-hand column in the initial reading. The reviewed edition restores it and maps shifted column numbers. A linear sequence of labels cannot show the spatial relations in the original diagrams.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 10261 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 60 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 56 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份 AI 讀稿分開留存，逐欄比對原圖，記錄改讀依據及仍有疑義之處。逐欄本收錄可辨訓點和小字，閱讀本略去旁訓。圖中文字分組記錄。框線、卦爻和點線位置請對照原圖。</p><p>Two separate AI readings were checked against the images, with reasons recorded for decisions and remaining uncertainties. The column edition retains visible reading marks. A separate reading text omits glosses. Diagram labels are transcribed in groups. Consult the source for the placement of lines, dots and hexagrams.</p>

## Notes

<p>千葉大學藏 81518–81519。千葉大學目錄作「鷲崎須承」，國書影像清單作「鷲崎順承」。003 扉頁與 016 卷上兩處的字形接近，暫從順，異讀待考。068 刊記與扉頁所載刊年相合。未附掃描，僅供歷史研究。</p><p>Source DOI 10.20730/300055451, shelfmarks 81518–81519. Chiba lists 鷲崎須承 and the NIJL manifest gives 鷲崎順承. The similar glyphs on frames 003 and 016 are provisionally read as 順. Scans are linked and excluded from the dataset. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《醫學玄旨》上下卷（鷲崎順承，千葉大學附屬圖書館亥鼻分館，國書 300055451） / Igaku genshi — Pulse Diagnosis and Medical Diagrams in Edo Japan (1728)*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055451-igaku-genshi/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055451-igaku-genshi/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).

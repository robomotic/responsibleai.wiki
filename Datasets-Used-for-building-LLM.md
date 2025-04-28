# Known datasets for LLM pre-training

Here is a detailed breakdown of the copyright-and-licensing status for each of the major web-crawled corpora used in large-language-model training. In summary, these datasets fall into four broad categories:

- **Custom-ToU/licensed-service** (Common Crawl): accessed under a bespoke terms-of-use agreement  
- **Open-data/attribution** (C4, FineWeb, Common Corpus): released under Creative-Commons–style or public-domain terms  
- **Open-source-code–licensed** (RedPajama, RedStone, OpenWebText packaging): code and tooling under Apache/MIT/GPL, data packaging varies  
- **Third-party/copyright-protected** (Books3, BookCorpus, YouTube Subtitles, The Pile portions, CCQA): often contain copyrighted works, require downstream users to secure permissions or fall under non-commercial/fair-use ambiguity  

Below you’ll find each dataset’s license requirements and what you must do (or cannot do) if you use it.

---

## 1. Common Crawl  
**License:** Custom Terms of Use (ToU) by Common Crawl Foundation   
- **Type:** Limited, non-exclusive, non-sublicensable license to access and use the crawled content.  
- **Requirements:** You must comply with their ToU (e.g. no unlawful use, preserve copyright notices, no redistribution beyond the ToU scope) and respect third-party content owners’ rights.   

---

## 2. C4 (Colossal Cleaned Crawled Corpus)  
**License:** Creative Commons Attribution 4.0 (CC BY 4.0) for data; Apache 2.0 for code samples   
- **Type:** CC BY 4.0 allows sharing and adaptation with attribution.  
- **Requirements:** You must provide appropriate credit, link to the license, and indicate if changes were made.  

---

## 3. RedPajama  
**License:** Apache 2.0 (for the data-preparation code)   
- **Type:** Permissive open-source license.  
- **Requirements:** Preserve copyright and license notices in code; patent grant included.  

---

## 4. FineWeb  
**License:** Open Data Commons Attribution 1.0 (ODC-BY 1.0)   
- **Type:** Permissive for data, requiring attribution.  
- **Requirements:** Credit the source (FineWeb) when redistributing or building upon the data.  

---

## 5. RedStone  
**License:** MIT (for the project content)   
- **Type:** Permissive open-source license.  
- **Requirements:** Preserve copyright notice and license text in all copies.  

---

## 6. OpenWebText  
- **Packaging (Gokaslan & Cohen distribution):** CC0 (“No rights reserved”) for the packaged data   
- **Scraper code (jcpeterson/openwebtext):** GPL 3.0   
- **Alternate implementation (EleutherAI/openwebtext2):** MIT   
- **Requirements:**  
  - For the packaged corpus: no restrictions (public-domain-style).  
  - For code: comply with GPL 3.0 (share-alike) or MIT (preserve notices).  

---

## 7. CCQA (Common Crawl Q&A)  
**License:** CC BY-NC (non-commercial) for most; MPL 2.0 for some components   
- **Type:** CC BY-NC prohibits commercial use; MPL 2.0 applies to specific submodules.  
- **Requirements:**  
  - CC BY-NC: attribution + non-commercial only.  
  - MPL 2.0: preserve notices and make modifications available under MPL.  

---

## 8. Books3  
**License:** **None** — contains copyrighted works used without permission; now defunct due to infringement claims   
- **Type:** Unauthorized inclusion of copyrighted books.  
- **Requirements:** Downstream users must obtain permissions from each rights holder or risk infringement; many platforms have removed the dataset.  

---

## 9. BookCorpus  
**License:** MIT (for the scraper/code); underlying books are copyrighted, no data-license   
- **Type:** Code is MIT-licensed, but the text scraped is still under individual book copyrights.  
- **Requirements:** You must respect each book’s copyright; MIT does not grant data rights.  

---

## 10. Project Gutenberg  
**License:** Public domain in U.S.; check local laws elsewhere; some items still under copyright   
- **Type:** Public domain for U.S. readers; “use and distribute freely.”  
- **Requirements:**  
  - U.S.: none.  
  - Outside U.S.: verify local copyright status for each title.  

---

## 11. The Pile  
**License:** MIT for the repository; data inherit source licenses (e.g. CC0, CC BY, public domain, or copyrighted)   
- **Type:** MIT for code; heterogeneous data licenses.  
- **Requirements:**  
  - Preserve MIT notices in code.  
  - For data subsets, comply with each subset’s license (e.g. CC0 for OpenWebText, CC BY-NC for CCQA, public domain for Gutenberg, etc.).  

---

## 12. Wikipedia (via Kaggle partnership)  
**License:** CC BY-SA 4.0 (text); various media under CC BY-SA or GFDL   
- **Type:** Share-Alike with attribution.  
- **Requirements:**  
  - Credit Wikipedia and include a link to CC BY-SA 4.0.  
  - Share derivative works under the same license.  

---

## 13. YouTube Subtitles  
**License:** Subject to YouTube Terms of Service for data; code/tools typically MIT or Apache 2.0   
- **Type:**  
  - **Data:** governed by YouTube’s Terms (no separate open-data license).  
  - **Code (e.g. youtube-transcript-api):** MIT  or Apache 2.0 for Google API examples.  
- **Requirements:**  
  - Abide by YouTube’s API and Terms of Service when collecting/using subtitles.  
  - For code, preserve license notices.  

---

## 14. Common Corpus  
**License:** Public domain dedication (verified open/public-domain)  ([[Releasing Common Corpus: the largest public domain dataset for training LLMs](https://huggingface.co/blog/Pclanglais/common-corpus)](https://huggingface.co/blog/Pclanglais/common-corpus))  
- **Type:** Public domain.  
- **Requirements:** None—intended for unrestricted reuse.  

---
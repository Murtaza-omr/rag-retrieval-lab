# مختبر RAG والبحث الاسترجاعي | RAG Retrieval Lab

![RAG Retrieval Lab](assets/banner.svg)

[![Live Demo](https://img.shields.io/badge/Live-Demo-22d3ee?style=for-the-badge)](https://murtaza-omr.github.io/rag-retrieval-lab/) [![Stars](https://img.shields.io/github/stars/Murtaza-omr/rag-retrieval-lab?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/rag-retrieval-lab)

**المبرمج مرتضى | Programmer Mortada**

🔴 **المعاينة الحية / Live preview:** https://murtaza-omr.github.io/rag-retrieval-lab/

## العربية

مختبر RAG (الاسترجاع المعزَّز بالتوليد) حقيقي يعمل بالكامل في المتصفح: أضف مستنداتك، قطّعها، افهرسها، ابحث فيها، وقيّم جودة الاسترجاع بالأرقام بدل التخمين. أدوات ضبط RAG منتشرة في شركات أمريكا وأوروبا ونادرة بالعربية في الشرق الأوسط.

### ما يحسبه فعلياً
- **تقطيع (Chunking)** بأربع استراتيجيات: نافذة كلمات منزلقة، أحرف ثابتة، جُمل، فقرات — مع حجم وتداخل (Overlap) قابلين للضبط، ومدى منزلقات يتكيف مع كل استراتيجية.
- **فهرسة حقيقية**: تطبيع عربي (إ/أ→ا، ة→ه، حذف التشكيل والتطويل)، حذف كلمات وقف عربي/إنجليزي، قاموس تكرارات ومفردات وزمن بناء مقاس فعلياً.
- **ثلاث طرق بحث**: BM25 (k1=1.5, b=0.75)، TF-IDF بتشابه جيب التمام، وHybrid بدمج RRF — مع تظليل المصطلحات المطابقة ودرجات وزمن بحث مقاس.
- **تقييم موسوم**: Recall@K وPrecision@K وMRR وnDCG@K للطرق الثلاث على حالات تكتبها أنت، مع تخطي الحالات التي عبارتها غير موجودة أصلاً بدل احتسابها صفراً.
- **لوحة تحكم بارزة** بثمانية مؤشرات حية + رسم توزيع أحجام المقاطع + رسم مقارنة الطرق، وسجل أحداث حقيقي.
- **تصدير** المقاطع والإعدادات JSON ونتائج التقييم CSV.
- مساعد «صابونة AI» داخل المشروع يشرح ويقرأ بياناتك الحالية، والأسئلة العامة عبر خدمة صابونة — دون أي مفتاح API منك.

> صدق تقني: هذا استرجاع معجمي حقيقي (BM25/TF-IDF/RRF) — خط الأساس القياسي الذي تُقاس عليه أنظمة RAG قبل التضمينات العصبية (Embeddings). لا يدّعي أنه تضمينات، ومستنداتك لا تغادر متصفحك أبداً.

### طريقة الاستخدام
1. أضف مستنداتك الحقيقية (لصق أو رفع ‎.txt/.md‎) أو ابدأ بنص البداية التجريبي.
2. اختر استراتيجية التقطيع وحجمه والتداخل، وراقب لوحة التحكم تتحدث فوراً.
3. ابحث من تبويب البحث وقارن BM25 وTF-IDF وHybrid على نفس الاستعلام.
4. في تبويب التقييم اكتب حالات: `استعلام => عبارة يجب أن تكون في المقطع الصحيح` ثم قيّم الطرق الثلاث.
5. غيّر حجم المقطع أو التداخل وأعد التقييم حتى تصل لأعلى Recall وMRR — هكذا تُضبط أنظمة RAG الحقيقية.
6. صدّر المقاطع والإعدادات والنتائج لخط أنابيبك.

## English

A real RAG (Retrieval-Augmented Generation) lab running fully in the browser: add your documents, chunk them, index them, search them, and measure retrieval quality with numbers instead of guessing. RAG tuning tools are common in US/European companies and rare in Arabic in the Middle East.

### What it really computes
- **Chunking** in four strategies: sliding word window, fixed characters, sentences, paragraphs — with adjustable size and overlap, and slider ranges that adapt per strategy.
- **Real indexing**: Arabic normalization (إ/أ→ا, ة→ه, diacritic stripping), Arabic/English stopword removal, term frequencies, vocabulary, and measured build time.
- **Three search methods**: BM25 (k1=1.5, b=0.75), TF-IDF cosine similarity, and Hybrid RRF fusion — with matched-term highlighting, scores, and measured query latency.
- **Labeled evaluation**: Recall@K, Precision@K, MRR and nDCG@K for all three methods on cases you write; cases whose phrase is absent are skipped, not scored zero.
- **Prominent dashboard** with eight live indicators + chunk-size histogram + method comparison chart, and a real event log.
- **Export** chunks and config as JSON and evaluation results as CSV.
- **Sabouna AI** assistant inside the project explains and reads your current data; general questions go through the Sabouna service — no API key from you.

> Technical honesty: this is real lexical retrieval (BM25/TF-IDF/RRF) — the standard baseline RAG systems are measured against before neural embeddings. It does not claim to be embeddings, and your documents never leave your browser.

### How to use
1. Add your real documents (paste or upload .txt/.md) or start with the starter sample.
2. Choose chunking strategy, size and overlap; watch the dashboard update instantly.
3. Search in the Search tab and compare BM25, TF-IDF and Hybrid on the same query.
4. In the Evaluation tab write cases: `query => phrase that must be in the correct chunk`, then evaluate all three methods.
5. Change chunk size or overlap and re-evaluate until Recall and MRR peak — that is how real RAG systems are tuned.
6. Export chunks, config and results for your pipeline.

---

**المبرمج مرتضى | Programmer Mortada** · هندسة ذكاء اصطناعي | AI Engineering

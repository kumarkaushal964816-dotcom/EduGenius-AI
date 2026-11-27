EDUGENIUS AI — MOBILE PWA PROTOTYPE

यह Android फोन के लिए बनाया गया शुरुआती installable web-app prototype है।

फोन पर चलाने के लिए:
1. ZIP को extract करें।
2. इन files को किसी HTTPS static hosting पर upload करना होगा।
3. Hosting link को Chrome में खोलें।
4. Chrome menu (⋮) > Add to Home screen / Install app चुनें।

महत्वपूर्ण सीमाएँ:
- यह अभी पूरा AI app नहीं है।
- Notes Maker, Study Chat और Quiz के लिए secure AI backend/API connection अभी जोड़ना बाकी है।
- अभी source text manually paste करना होगा; PDF/YouTube automatic import अभी शामिल नहीं है।
- Notes Library इसी browser/device में localStorage से save होती है।
- PWA install और offline shell के लिए HTTPS hosting आवश्यक है।
- API key को कभी index.html या किसी public file में न डालें।
- किसी paid API या hosting पर जाने से पहले अभिभावक की अनुमति लें और खर्च जाँचें।

अगला development चरण:
1. Secure backend deploy करना।
2. PDF text extraction और YouTube captions integration जोड़ना।
3. AI notes/chat/quiz endpoints को UI से connect करना।
4. PDF export, OCR और diagrams support जोड़ना।

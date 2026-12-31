# नहर साथी
हनुमानगढ़, गंगानगर और बीकानेर के किसानों के लिए ऑफ़लाइन PWA।

## शामिल फ़ाइलें
- `index.html` — सिंचाई, डिग्गी, खेत प्राथमिकता, छूटी बारी, मिट्टी pH/EC लॉग, प्रति पक्का बीघा लाभ, मौसम, किसान प्रोफ़ाइल, बैकअप/रिस्टोर व सेटिंग्स
- `sw.js` — ऑफ़लाइन कैशिंग (`nahar-saathi-v3`)
- `manifest.json` — होम स्क्रीन पर ऐप की तरह इंस्टॉल करने के लिए
- `README.md` — जानकारी और अपलोड स्टेप्स

## GitHub Pages पर चलाना
1. `github.com` पर नई Public repository बनाएँ।
2. चारों फ़ाइलें (`index.html`, `sw.js`, `manifest.json`, `README.md`) अलग-अलग अपलोड करके Commit करें।
3. **Settings > Pages > Branch: `main`, Folder: `/(root)` > Save**।
4. Chrome में लिंक खोलें और **Add to Home screen** चुनें।

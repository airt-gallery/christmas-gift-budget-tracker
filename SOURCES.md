# Sources for the Christmas gift budget tracker

Checked on Wed 9 Dec 2026. The app gives no prices, budgets or money advice of its own: it only adds up the amounts you type in (general guide only, not financial advice). These are the references for how the app works. Nothing was copied: no code, tables, wording, images or logos.

## Money in whole cents

- MDN Web Docs, "Number": the JavaScript Number type is a double-precision 64-bit binary IEEE 754 value, so it can represent fractional values but with limits on precision (which is why `0.1 + 0.2` is not exactly `0.3`, checked on the box with Node.js on 9 Dec 2026). The app stores money as whole cents instead. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number

## The app's data and buttons

- MDN Web Docs, "Window: localStorage property": data saved in the browser for this page only. https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
- MDN Web Docs, "Node: textContent property": unlike innerHTML, textContent does not parse its value as HTML. https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent
- MDN Web Docs, "<datalist>": suggests names already on the list as you type. https://developer.mozilla.org/en-US/docs/Web/HTML/Element/datalist
- W3C, Understanding WCAG 2.2, Success Criterion 2.5.5 "Target Size (Enhanced)": targets of at least 44 by 44 CSS pixels. https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html

## Notes

- Names, gifts and amounts in the video and tests (Nanna June, Uncle Des, Tilly, Sam; garden gloves, crossword book, cricket ball, beach towel, board game, fishing rod) are made up for the demo.
- No personal details or bank details are collected. Nothing is sent anywhere.

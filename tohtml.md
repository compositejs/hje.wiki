# JSON2HTML

You can use this to convert a JSON model to HTML view part.

Following is a sample.

```typescript
import * as Hje from 'hje';

let ele = document.createElement("div");
document.body.appendChild(ele);

Hje.render(ele, {
    attr: {
        type: "circle",
    },
    style: {
        "color": "#808080", "font-size": "14px"
    },
    on: {
        click(ev) { console.log("ul click", ev); }
    },
    children: [
        {
            tagName: "ul",
            children: [
                { tagName: "li", children: "ABCDEFG" },
                { tagName: "li", children: "HIJKLMN" },
                { tagName: "li", children: "OPQ RST" },
                { tagName: "li", children: "UVW XYZ" },
            ]
        }
    ]
});
```

[Back](../README)

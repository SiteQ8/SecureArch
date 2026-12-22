<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="about/logo-dark.svg">
    <img src="about/logo.svg" height="84" alt="SecureArch">
  </picture>
</p>
<!-- /logo -->

# SecureArch

SecureArch is a drawing board in the browser for anyone planning a system. Place the components in their zones and connect them, and it lists the threats they face and writes a risk report. The tool is one HTML file with no dependencies and no server, and nothing you draw leaves your machine.

Open it at **https://siteq8.github.io/SecureArch/**

![An online service on the canvas: the internet, a DMZ and an internal network, with the database selected](screenshot.png)

## What it holds

- **Designer.** 26 components in six groups and four kinds of zone. A component belongs to the zone it stands in. Each connection has a protocol, and says whether it is encrypted and whether it is trusted.
- **Threat model.** Every component brings the threats its type usually faces, listed under the six categories of STRIDE.
- **Risk report.** The components by risk, the connections that are not encrypted or not trusted, ten common controls and what the drawing shows about each, and the typical weaknesses of the parts you used.
- **Files.** Save a design and open it later, or export the report as an HTML page that prints well.

It opens with a sample design. Everything in it is made up.

## How to use it

1. Drag a component from the list onto the canvas, or press it to add it in the middle.
2. Press Zone to add an external, DMZ, internal or cloud zone. Drag its corner to resize it.
3. Press Connect, then the component to start from, then the one it reaches.
4. Select anything to change it on the right: its name, zone and risk, or the protocol, encryption and trust of a connection.
5. Read the threat model and the risk report in their tabs.

| Key | What it does |
|---|---|
| `V` | Select |
| `C` | Connect two components |
| `Z` | Add a zone |
| `F` | Fit the drawing to the screen |
| `Del` | Delete what is selected |
| Arrows | Move the selected component |
| `Esc` | Cancel |
| Wheel | Zoom |

Drag the empty canvas to move it. It works on a phone too.

## The components

| Group | Components |
|---|---|
| Network | Firewall, WAF, IDS or IPS, load balancer, VPN gateway, router |
| Compute | Web server, application server, API gateway, container, function |
| Data | Database, cache, object store, backup store, secret manager |
| Identity | Identity provider, MFA service, privileged access |
| Outside | Internet, browser, mobile app, partner API |
| Monitoring | SIEM, SOAR, log store |

## Run it yourself

Clone the repository and open `index.html`, or serve the folder:

```
git clone https://github.com/SiteQ8/SecureArch.git
cd SecureArch
python3 -m http.server 8000
```

## The file

A design is saved as `architecture.secarch.json`, plain JSON that can be kept in a repository and compared between versions:

```json
{
  "_tool": "SecureArch",
  "_version": "1.0",
  "nodes": [{ "id": "n5", "type": "firewall", "name": "Firewall", "x": 316, "y": 96, "zone": "dmz", "risk": "medium" }],
  "connections": [{ "id": "e14", "from": "n4", "to": "n5", "protocol": "HTTP", "encrypted": false, "trusted": false }],
  "zones": [{ "id": "z2", "type": "dmz", "x": 262, "y": 40, "w": 560, "h": 176 }]
}
```

Each node also carries its threats, its controls and your notes. Files saved by earlier versions open as they are.

## The references

The ten controls point to NIST SP 800-52, 800-53, 800-61, 800-63B and 800-92, ISO/IEC 27001:2022 Annex A and the CIS Controls v8.1. Three of the ten cannot be seen in a drawing, and the report says so.

## Limits

SecureArch knows types of component, not your system. The threats, controls and weaknesses it lists are the usual ones for each type, and the risk of a component is the one its type starts with until you change it. It scans nothing, and a report made here is a start for a review, not the result of one.

## Which tool for what

| You want | Use |
|---|---|
| To drag the parts into place and hand over a report | SecureArch |
| To write the design as text and learn where it is weak | [Mimar](https://github.com/SiteQ8/Mimar), which reads the shape of the design itself |
| A diagram from text, with no judgement on it | [Naqsha](https://github.com/SiteQ8/Naqsha) |
| A design to begin with | [Bunyan](https://github.com/SiteQ8/Bunyan), which asks about the system and suggests the patterns it needs |

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

SecureArch is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). The ten controls carry their numbers in ISO 27001, the CIS Controls and other references. When one of these has a new edition, the number changes in the tool and in the references of the chapter. It adds:

- Ten common controls, which of them a drawing can show and which need other evidence (chapter 5, Principles of Security Engineering and Risk)
- The usual threats of 26 types of component, from the firewall to the log store, and the controls that answer them (chapter 8, Network and Cloud Security, Residency and Sovereignty)
- A board for the chapter’s first exercise, drawing an architecture with its zones, components and flows (chapter 11, Security Architecture in Practice)

The [About page](https://siteq8.github.io/SecureArch/about/) shows where each of these lands in the book.

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

&rlm;SecureArch لوحة رسم في المتصفح لمن يخطط نظاما، يضع عليها المكونات في مناطقها ويصل بينها، فتعرض له تهديداتها وتكتب تقريرا بمخاطرها.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

للضوابط العشرة أرقام في ISO 27001 وضوابط CIS وغيرهما، فإذا صدرت نسخة جديدة من مرجع منها تغير الرقم في الأداة وفي خريطة الأطر في آخر الفصل.

- عشرة ضوابط شائعة، ما يظهر منها في رسم النظام وما يحتاج إلى دليل آخر (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- التهديدات المعتادة لستة وعشرين نوعا من المكونات، من جدار الحماية إلى مخزن السجلات، والضوابط التي تقابلها (الفصل 7، أمن الشبكات)
- لوحة يحل عليها القارئ تمرين رسم المعمارية المرجعية بمناطقها ومكوناتها واتصالاتها (الفصل 13، المعمارية الأمنية)

في [صفحة عن الأداة](https://siteq8.github.io/SecureArch/about/ar/) موضع كل إضافة من فصول الكتاب.

<br clear="both">

</div>
<!-- /about -->

## Licence

MIT. See [LICENSE](LICENSE).

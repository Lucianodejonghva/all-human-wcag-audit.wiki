## Lighthouse Audit

Voor het testen van de accessibility van een website, heb ik gekozen voor de website van NOS.

![](https://i.gyazo.com/0a771403791f883ac02e8b20f76332df.png)

### Goede uitkomsten:

`[aria-*] attributes match their roles`

`[aria-hidden="true"] is not present on the document <body>`

`[role]s have all required [aria-*] attributes`

`[role] values are valid`

`[aria-*] attributes have valid values`

`[aria-*] attributes are valid and not misspelled`

`Buttons have an accessible name`

`Image elements have [alt] attributes`

`[user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.`

`[aria-hidden="true"] elements do not contain focusable descendents`

`The page contains a heading, skip link, or landmark region`

`Document has a <title> element`

`<html> element has a [lang] attribute`

`<html> element has a valid value for its [lang] attribute`

`Links have a discernible name`

`Lists contain only <li> elements and script supporting elements (<script> and <template>).`



`List items (<li>) are contained within <ul> or <ol> parent elements`

Er zijn geen slordige list elementen gebruikt buiten de parent elementen.

`No element has a [tabindex] value greater than 0`

Er is geen element in de html met een hogere tabindex dan 0, waardoor de volgorde wanneer je op tab drukt, correct blijft.

`Heading elements appear in a sequentially-descending order`

De header elementen zijn correct gebruikt.

### Problemen: 

`Background and foreground colors do not have a sufficient contrast ratio.`

Het kleuren verschil tussen de tekst en de achtergrond van de site is te klein, waardoor het voor slechtziende moeilijk wordt om hier onderscheid in te maken.
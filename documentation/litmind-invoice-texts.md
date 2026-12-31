# The texts of Litmind's invoice design: a draft

A draft for the owner to read. It is the table to paste into the design's form in Numbers when
Litmind's issuer is set up (Phase 7), in the format that form takes. Nothing in Numbers uses it
yet. See [[migration#As built: the documents]] and [[litmind-integration]].

## Where each text comes from

Litmind draws its invoice from code (`invoice.class.php`, `buildPdf`) with the words of its own
`texts` tables. The labels, the two help lines, the PayPal sentence and the privacy paragraph
below are Litmind's own, word for word, in the four languages it has them in: Spanish, English,
French and Catalan. Those are also the only four languages any invoiced member reads in (6,523
Spanish, 916 English, 214 Catalan, 22 French), so no other is needed. English is the design's own
language: a text missing in another falls back to it.

## What is not Litmind's wording, to read with care

1. **The legal name in the privacy paragraph.** Litmind fills it from its configuration at the
   moment it draws. A design's text is fixed, so the draft says "Litmind Labs, S.L.U.". A design
   is never edited: if the name changes, a new design is added and earlier invoices keep theirs.
   Invoices imported under the earlier identities would carry this paragraph with today's name,
   exactly as Litmind draws them today.
2. **The three addresses.** Litmind builds them from its own address and the reader's language.
   The draft writes them plainly: `https://www.litmind.com/payments`,
   `https://www.litmind.com/membership/status`, `https://www.litmind.com/support`, and
   `support@litmind.com`. To check: whether they should carry the language in the path.
3. **A refund's title.** Litmind prints "Factura" on a refund too. It has a text "Factura de
   abono" that the PDF does not use. The draft says "Factura rectificativa" and adds a line
   Litmind does not print, "Rectifica la factura" with the code of the invoice corrected. A
   question for Victor: which title a corrective invoice must carry.
4. **Catalan, the PayPal sentence.** Litmind's says "aneu de transacció" (a machine's
   translation of "id"). The draft says "identificador de transacció".
5. **"Paypal" is written "PayPal"** everywhere, and two stray spaces in the French and Catalan
   privacy paragraphs are gone.
6. **The date.** Litmind prints day/month and a two digit year (`7/2/26`), and month first for
   whoever reads with American settings. The draft prints `7/2/2026`, the same for everyone.
7. **The money.** Litmind's shape is kept: `3,95€` and `US$3.95`, a comma for decimals except in
   English.

## One real difference in the figures printed, for the owner to decide

**Litmind prints every figure rounded to two decimals** (and with none when it is whole: `6€`),
whatever it stores. Numbers prints a figure with the decimals the invoice has, which for
Litmind's invoices is four. The same invoice reads:

| | Litmind's PDF today | Numbers, as built |
|---|---|---|
| Subtotal | 3,26€ | 3,2636€ |
| IVA 21% | 0,69€ | 0,6854€ |
| Total | 3,95€ | 3,9490€ |

Both are true to what is stored. Litmind's is what a customer expects to read, though its printed
figures do not always add up (3,26 + 0,69 is 3,95 here, and is not for other amounts). Numbers
has no setting for this today. The choices: print what is stored (as built); print two decimals
as Litmind does (a setting of the design, to build); or issue Litmind's invoices in two decimals
from the cutover on (a tax rule set of two decimals: the figures themselves change, so that one
is Victor's question too).

## The table

```
[es]
title = Factura
correction_title = Factura rectificativa
number = Número de factura
date = Fecha
corrects = Rectifica la factura
issuer_name = Razón social
issuer_tax_id = NIF / VAT ID
issuer_address = Dirección
customer = Cliente
customer_name = Nombre
customer_tax_id = Identificación fiscal
customer_address = Dirección
subtotal = Subtotal
vat = IVA
withholding = IRPF
total = Total
note_1 = Descarga tus facturas y configura tus datos de facturación desde aquí: https://www.litmind.com/payments
note_2 = Gestiona tu subscripción o desactiva las renovaciones automáticas desde aquí: https://www.litmind.com/membership/status
paid.paypal = Pagado a través de PayPal el día {date}, id de transacción PayPal: {transaction}
small_print = Litmind Labs, S.L.U. es el Responsable del tratamiento de los datos personales proporcionados bajo su consentimiento y le informa de que estos datos serán tratados de conformidad con lo dispuesto en el Reglamento (UE) 2016/679, de 27 de abril (GDPR), y la Ley Orgánica 3/2018, de 5 de diciembre (LOPDGDD), con la finalidad de mantener una relación comercial (en base a una relación contractual, obligación legal o interés legítimo) y conservarlos durante no más tiempo del necesario para mantener el fin del tratamiento o mientras existan prescripciones legales que dictaminen su custodia. No se comunicarán los datos a terceros, salvo obligación legal. Asimismo, se le informa de que puede ejercer los derechos de acceso, rectificación, portabilidad y supresión de sus datos y los de limitación y oposición a su tratamiento a través del servicio de soporte en https://www.litmind.com/support o vía e-mail a support@litmind.com, y el de reclamación a través de www.aepd.es.
date_format = {d}/{m}/{yyyy}
decimal_separator = ,
thousands_separator = .
money.EUR = {amount}€
money.USD = US${amount}

[en]
title = Invoice
correction_title = Corrective invoice
number = Invoice number
date = Date
corrects = Corrects invoice
issuer_name = Legal name
issuer_tax_id = NIF / VAT ID
issuer_address = Address
customer = Customer
customer_name = Name
customer_tax_id = Tax ID
customer_address = Address
subtotal = Subtotal
vat = VAT
withholding = Income Tax (IRPF)
total = Total
note_1 = Download your invoices and configure your billing information from here: https://www.litmind.com/payments
note_2 = Manage your subscription or disable automatic renewals from here: https://www.litmind.com/membership/status
paid.paypal = Paid via PayPal on {date}, PayPal transaction id: {transaction}
small_print = Litmind Labs, S.L.U. is the Controller of the personal data provided with your consent and informs you that these data will be processed in accordance with the provisions of Regulation (EU) 2016/679 of 27 April (GDPR) and Organic Law 3/2018 of 5 December (LOPDGDD) for the purpose of maintaining a business relationship (based on a contractual relationship, legal obligation or legitimate interest) and retaining them for no longer than necessary to maintain the purpose of the processing or as long as there are legal requirements dictating their safekeeping. The data will not be communicated to third parties, except under legal obligation. Likewise, you are informed that you may exercise your rights of access, rectification, portability and deletion of your data and your rights of limitation and opposition to their processing through the support service at https://www.litmind.com/support or via email at support@litmind.com, and your right to make a claim through www.aepd.es.
date_format = {d}/{m}/{yyyy}
decimal_separator = .
thousands_separator = ,
money.EUR = {amount}€
money.USD = US${amount}

[fr]
title = Facture
correction_title = Facture rectificative
number = Numero de facture
date = Date
corrects = Rectifie la facture
issuer_name = Raison sociale
issuer_tax_id = NIF / VAT ID
issuer_address = Adresse
customer = Client
customer_name = Nom
customer_tax_id = Identification fiscale
customer_address = Adresse
subtotal = Subtotal
vat = T.V.A.
withholding = Impôt sur le revenu (IRPF)
total = Total
note_1 = Téléchargez vos factures et configurez vos informations de facturation à partir d'ici : https://www.litmind.com/payments
note_2 = Gérez votre abonnement ou désactivez les renouvellements automatiques à partir d'ici : https://www.litmind.com/membership/status
paid.paypal = Payé via PayPal le {date}, identifiant de transaction PayPal : {transaction}
small_print = Litmind Labs, S.L.U. est le responsable du traitement des données personnelles fournies avec votre consentement et vous informe que ces données seront traitées conformément aux dispositions du règlement (UE) 2016/679 du 27 avril (RGPD) et de la loi organique 3/2018, du 5 décembre (LOPDGDD), dans le but d'entretenir une relation commerciale (fondée sur une relation contractuelle, une obligation légale ou un intérêt légitime) et de ne plus les conserver que nécessaire pour maintenir l’objectif du traitement ou tant qu’il existe des exigences légales qui dictent sa garde. Les données ne seront pas communiquées à des tiers, sauf obligation légale. De même, vous êtes informé que vous pouvez exercer les droits d'accès, de rectification, de portabilité et de suppression de vos données ainsi que ceux de limitation et d'opposition à leur traitement via le service support à https://www.litmind.com/support ou par e-mail à support@litmind.com, et la réclamation via www.aepd.es.
date_format = {d}/{m}/{yyyy}
decimal_separator = ,
thousands_separator = .
money.EUR = {amount}€
money.USD = US${amount}

[ca]
title = Factura
correction_title = Factura rectificativa
number = Número de factura
date = Data
corrects = Rectifica la factura
issuer_name = Raó social
issuer_tax_id = NIF / VAT ID
issuer_address = Direcció
customer = Client
customer_name = Nom
customer_tax_id = Identificació fiscal
customer_address = Direcció
subtotal = Subtotal
vat = IVA
withholding = IRPF
total = Total
note_1 = Descarrega les teves factures i configura les teves dades de facturació des d'aquí: https://www.litmind.com/payments
note_2 = Gestiona la teva subscripció o desactiva les renovacions automàtiques des d'aquí: https://www.litmind.com/membership/status
paid.paypal = Pagat a través de PayPal el dia {date}, identificador de transacció PayPal: {transaction}
small_print = Litmind Labs, S.L.U. és el Responsable del tractament de les dades personals proporcionades sota el vostre consentiment i us informa que aquestes dades seran tractades de conformitat amb el que disposa el Reglament (UE) 2016/679, de 27 d'abril (GDPR), i la Llei Orgànica 3/2018, de 5 de desembre (LOPDGDD), amb la finalitat de mantenir una relació comercial (en base a una relació contractual, obligació legal o interès legítim) i conservar-los durant no més temps del necessari per mantenir la fi del tractament o mentre hi hagi prescripcions legals que en dictaminin la custòdia. No es comunicaran les dades a tercers, tret d'obligació legal. Així mateix, se us informa que podeu exercir els drets d'accés, rectificació, portabilitat i supressió de les vostres dades i els de limitació i oposició al vostre tractament a través del servei de suport a https://www.litmind.com/support o via e-mail a support@litmind.com, i el de reclamació a través de www.aepd.es.
date_format = {d}/{m}/{yyyy}
decimal_separator = ,
thousands_separator = .
money.EUR = {amount}€
money.USD = US${amount}
```

Checked against Numbers' own reader of this format (`DesignTexts::parse`): four languages, 25
texts each.

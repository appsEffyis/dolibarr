# LodinPay pour Dolibarr

Module Dolibarr qui ajoute un lien de paiement et un QR code à vos factures clients.
Vos clients paient par virement instantané depuis leur application bancaire, auprès de plus de 200 banques européennes.

[English version](#english)

## Fonctionnement

1. Vous validez une facture dans Dolibarr : LodinPay crée le lien de paiement.
2. Le lien et le QR code s'affichent sur la fiche de la facture.
3. Le PDF de la facture porte un bandeau de paiement, avec un bouton « Payer maintenant » et le QR code.
4. Votre client clique ou scanne, puis valide le paiement depuis son application bancaire.
5. Sur la fiche de la facture, cliquez sur « Sync payment status » : la facture passe au statut « Payée » dès que le paiement est confirmé.

Chaque paiement apparaît aussi, en temps réel, dans votre espace marchand Lodin.

## Prérequis

- Dolibarr 17.0 ou supérieur, avec le module Factures activé
- PHP 7.4 ou supérieur, avec l'extension cURL
- Des factures en euros
- Un compte marchand Lodin : https://merchant.lodinpay.com

## Installation

1. Téléchargez le module depuis le [Dolistore](https://www.dolistore.com/product.php?id=2833) ou depuis ce dépôt.
2. Décompressez le dossier `lodinpay` dans `htdocs/custom/`.
3. Dans Dolibarr, ouvrez Accueil > Configuration > Modules/Applications et activez LodinPay.

## Configuration

1. Dans votre espace marchand Lodin, rubrique Intégrations, choisissez Dolibarr et copiez votre Client ID et votre Client Secret.
2. Dans Dolibarr, ouvrez la page de configuration du module LodinPay, collez ces deux identifiants, puis enregistrez.

## À savoir avant d'activer le module

- **Modèle de facture.** À l'activation, le modèle PDF `lodinpay` devient le modèle de facture par défaut. Le bandeau de paiement n'apparaît que sur ce modèle. À la désactivation, le modèle `sponge` est rétabli.
- **Données transmises.** À la validation d'une facture, le module transmet à Lodin sa référence, son montant, ses lignes et son PDF. L'image du QR code est produite par le service `api.qrserver.com`, qui reçoit pour cela le lien de paiement.

## Tarif

Le module est gratuit. Il nécessite un abonnement Lodin : 0 % de commission, 30 jours gratuits, puis 10 € HT par mois, sans engagement.

Lodin est agréé par la Banque de France (CIB 17758).

## Aide

- Documentation : https://doc.lodinpay.com/docs/plugins/dolibarr/install
- Assistance : https://merchant.lodinpay.com/auth/support
- Site : https://lodinpay.com

---

<a id="english"></a>

# LodinPay for Dolibarr

Dolibarr module that adds a payment link and a QR code to your customer invoices.
Your customers pay by instant bank transfer from their banking app, with more than 200 European banks.

## How it works

1. You validate an invoice in Dolibarr: LodinPay creates the payment link.
2. The link and the QR code are displayed on the invoice card.
3. The invoice PDF carries a payment banner, with a "Pay now" button and the QR code.
4. Your customer clicks or scans, then approves the payment in their banking app.
5. On the invoice card, click "Sync payment status": the invoice is set to "Paid" once the payment is confirmed.

Each payment also shows up, in real time, in your Lodin merchant space.

## Requirements

- Dolibarr 17.0 or higher, with the Invoices module enabled
- PHP 7.4 or higher, with the cURL extension
- Invoices in euros
- A Lodin merchant account: https://merchant.lodinpay.com

## Installation

1. Download the module from the [Dolistore](https://www.dolistore.com/product.php?id=2833) or from this repository.
2. Extract the `lodinpay` folder into `htdocs/custom/`.
3. In Dolibarr, open Home > Setup > Modules/Applications and enable LodinPay.

## Setup

1. In your Lodin merchant space, under Integrations, select Dolibarr and copy your Client ID and Client Secret.
2. In Dolibarr, open the LodinPay module setup page, paste both credentials, then save.

## Before you enable the module

- **Invoice template.** On activation, the `lodinpay` PDF template becomes the default invoice template. The payment banner only appears on this template. On deactivation, the `sponge` template is restored.
- **Data sent.** When an invoice is validated, the module sends its reference, amount, lines and PDF to Lodin. The QR code image is produced by the `api.qrserver.com` service, which receives the payment link for that purpose.

## Pricing

The module is free. It requires a Lodin subscription: 0% commission, 30 days free, then €10 excl. tax per month, no commitment.

Lodin is licensed by the Banque de France (CIB 17758).

## Help

- Documentation: https://doc.lodinpay.com/docs/plugins/dolibarr/install
- Support: https://merchant.lodinpay.com/auth/support
- Website: https://lodinpay.com

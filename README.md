# Pay Studio — EUR to ZAR

Estimate weekly pay in rand. Enter your hourly rate in euros, your weekly hours, and any optional weekly overrides. Both four- and five-week estimates are shown. Leave the exchange adjustment blank for no deduction, or select Bank quote to enter the rate your bank offered.

## On Android

Open the published site in Chrome. From the three-dot menu, choose Install and create shortcut → Install. If Chrome offers only Create shortcut or Add to Home screen, use that instead. Install from the hosted HTTPS link, not from GitHub's source-code view.

## Privacy

Every fresh load starts blank. The page does not save or transmit your pay, hours, or bank quote. It fetches only the public EUR/ZAR quote from biquote, every 15 seconds while visible and online. The market quote is indicative and is not the bank's payout rate.

## Hosting

Publish these static files together at the root of an HTTPS site. No dependencies, API key, or backend are needed. To run locally, open index.html in a browser. Local file handling varies on Android; the HTTPS site is the recommended phone experience.

## Automatic South African tax estimate

Enter pay and weekly hours; no PAYE entry is required. The app projects annual taxable income from the average of filled-in weeks, a default of 52 paid weeks, and the displayed exchange quote before any separate adjustment. Blank weeks are ignored. A zero you explicitly enter is counted. The 2027 SARS tax table and age-based rebates apply from 1 March 2026 to 28 February 2027. The default age band is under 65.

Under Tax assumptions and overrides, adjust paid weeks and age or supply your total annual taxable income in rand after allowable deductions. Each pay scenario uses the estimated average tax rate to set aside a share of that payout. The estimate assumes no employer withholding or tax credits. It is not a tax return or an IRP6 calculation. The live quote is for planning, not tax-return conversion. No personal entries are saved or sent.

- [SARS individual rates and rebates](https://www.sars.gov.za/tax-rates/income-tax/rates-of-tax-for-individuals/)
- [SARS provisional tax](https://www.sars.gov.za/types-of-tax/provisional-tax/)

### Monthly comparison

In **Tax**, choose **Monthly comparison**. Each card assumes its gross is paid 12 times, then divides the estimated annual SARS tax by 12. For a rand-only comparison, use **After tax, before FX adjustment**. Any FX adjustment appears separately. Switch back to the variable-week forecast for annual projections based on expected paid weeks. All entries reset on reload.

# Pay Studio — EUR to ZAR

Estimate weekly pay in rand. Enter your hourly rate in euros, your weekly hours, and any optional weekly overrides. Both four- and five-week estimates are shown. Leave the exchange adjustment blank for no deduction, or select Bank quote to enter the rate your bank offered.

## On Android

Open the published site in Chrome. From the three-dot menu, choose Install and create shortcut → Install. If Chrome offers only Create shortcut or Add to Home screen, use that instead. Install from the hosted HTTPS link, not from GitHub's source-code view.

## Privacy

Every fresh load starts blank. The page does not save or transmit your pay, hours, or bank quote. It fetches only the public EUR/ZAR quote from biquote, every 15 seconds while visible and online. The market quote is indicative and is not the bank's payout rate.

## Hosting

Publish these static files together at the root of an HTTPS site. No dependencies, API key, or backend are needed. To run locally, open index.html in a browser. Local file handling varies on Android; the HTTPS site is the recommended phone experience.

## Optional South African tax estimate

The SARS 2027 individual brackets and age-based rebates cover 1 March 2026 to 28 February 2027. Enter annual taxable income in rand after allowable deductions, the age band at the end of the tax year, and expected annual PAYE if applicable. The remaining estimated tax is divided by 12 and subtracted from both monthly pay estimates. This is a budgeting estimate, not a tax return, an IRP6 calculation, or a withholding calculation. Live EUR/ZAR is separate from tax-return currency conversion. The inputs are never saved or sent.

- [SARS individual rates and rebates](https://www.sars.gov.za/tax-rates/income-tax/rates-of-tax-for-individuals/)
- [SARS provisional tax](https://www.sars.gov.za/types-of-tax/provisional-tax/)

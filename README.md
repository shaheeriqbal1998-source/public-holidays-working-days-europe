# Public holidays and working days 2026 and 2027: UK, Ireland, Germany, France

Free data files for payroll, rota and project planning. They cover 33 calendars: the three UK bank holiday calendars, Ireland, all 16 German states with their local variants, and France with Alsace-Moselle and the overseas departments.

Every weekday and working day total was counted a second time with a separate Python script before publishing.

## Files

| File | What is in it |
| --- | --- |
| `data/public-holidays.csv` | One row per holiday: date, weekday, country, region, name |
| `data/working-days-by-month.csv` | Working days per month, Monday to Friday and Monday to Saturday |
| `data/working-days-by-year.csv` | The same totals per year |
| `data/public-holidays.json` | Everything above, grouped by region |
| `data/ics/` | UK bank holidays as calendar files for Google, Apple and Outlook |

All files are UTF-8.

## Working days in 2027

Monday to Friday, without public holidays:

| Region | Working days |
| --- | --- |
| England and Wales | 253 |
| Scotland | 252 |
| Northern Ireland | 251 |
| Ireland | 253 |
| Nordrhein-Westfalen | 254 |
| Bayern | 253 |
| Berlin | 255 |
| Niedersachsen | 256 |
| France métropolitaine | 254 |

The other regions are in `working-days-by-year.csv`.

## Good to know

- UK dates are the bank holidays people actually get off, so substitute days are listed. In 2027 Christmas Day is a Saturday and Boxing Day a Sunday, so the days off are Monday 27 and Tuesday 28 December.
- Scotland 2026 includes the extra bank holiday on 15 June for the World Cup.
- Brandenburg lists Easter Sunday and Whit Sunday, which are public holidays there. They do not change the Monday to Friday totals.
- `by15`, `augsburg`, `snc` and `thc` are for places in Bayern, Sachsen and Thüringen where extra local holidays apply.
- `als` includes Good Friday (Vendredi saint). `als0` does not, because it applies only in some municipalities of Alsace-Moselle.
- An employer can give different days off. This is reference data, not legal advice.

## Sources

- UK: [GOV.UK bank holidays](https://www.gov.uk/bank-holidays)
- Ireland: [Workplace Relations Commission](https://www.workplacerelations.ie/en/what_you_should_know/public-holidays/)
- Germany: [Deutsche Bundesbank, holidays 2027 (PDF)](https://www.bundesbank.de/resource/blob/764518/3629a4cd43381209f860d4e5a190fede/472B63F073F071307366337C94F8C870/feiertage-in-deutschland-1-data.pdf) and the holiday laws of the states
- France: [Service-Public.fr, jours fériés](https://www.service-public.gouv.fr/particuliers/vosdroits/F2405)

## Use it without code

The same calendars run in these free calculators. They need no account.

- [Working days calculator for the UK and Ireland](https://europatoolkit.com/en/working-days-calculator/)
- [Arbeitstage-Rechner für alle Bundesländer](https://europatoolkit.com/de/arbeitstage-rechner/)
- [Calcul des jours ouvrés](https://europatoolkit.com/fr/calcul-jours-ouvres/)

## Licence

[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). You can use the files for anything, including commercial work, if you credit [EuropaToolkit](https://europatoolkit.com/) with a link.

Found a wrong date? Open an issue or write to contact@europatoolkit.com.

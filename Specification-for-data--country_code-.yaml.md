# Specification for data

Source data are located in the `/data` folder.

## Folder structure

Every country has own file with name of `country code`.

<!-- !tree -->
```
data
├── countries
└──── <country_code>.yaml
```
<!-- tree! -->
_Example: Slovakia has country code `SK` so in the `data/countries` folder will be file `SK.yaml` which contain all name days._

## Structure of <country_code>.yaml

File contain all name days for country in specific format.

The structure looks as follows:

```yaml
namedays:
  <country_code>:
    countrie:
      sk: Slovenská republika  # name of country
      en: Slovakia             # name of country in en
    days:
      ...
      <date>:                  # date format "MM-DD", e.g. 06-29
        - name: Peter
          sex: M
        - name: Pavol          # name as string
          sex: M               # general usage for gender, choose one: M (male) | F (female) | B (both)
        - name: Petra
          sex: F
      ...
```
- `<country_code>` is the IANA code of the country
- `<date>` is in the two digit number format

## Grammar for day rules

### Fixed Date

A fixed day in a year is attributed with `MM-DD` in ISO notation.

**Examples**:

- `01-01` is January first
- `12-11` is December 11th

### Sex types of names

Different names for female and male are used in culture. Also there exist unisex names.

**Options**:

- `"M"` - male
- `"F"` - female
- `"B"` - both
================================================================================
README
Dataset: Religious Minorities in Pakistan's News Media (2023-2024)
================================================================================

OVERVIEW
--------
This dataset contains the coded variables for all 93 online news stories
analysed in the research report "Counted, But Not Covered: Religious
Minorities in Pakistan's News Media." Each row represents one news story
mentioning a religious minority (Christian, Hindu, Ahmadi, Sikh, or other),
collected from Dawn (English) and Nawai Waqt (Urdu) over a twelve-month
period.

  Created by:        Bilal Saleem (SB Qureshii) - Journalist & GIS Researcher
  Publisher:          LEDE Times
  Total stories:      93
  Dawn English:       57 stories
  Nawai Waqt Urdu:    36 stories
  Nominal time window: 1 May 2023 - 30 April 2024


HOW THE DATA WAS COLLECTED
---------------------------
Stories were identified through keyword searches (Christian, Hindu, Ahmadi,
Sikh) across both outlets' online archives, manually reviewed for relevance,
and logged by hand into a coding sheet capturing: publication date, city,
by-line status, affected minority community, story format (new vs.
follow-up), subject (individual vs. community), approximate story length,
and dominant story angle.


FILES IN THIS PACKAGE
----------------------
1. minorities_media_dataset_2023-2024.csv
   The full 93-row dataset in plain-text CSV format. Opens in any
   spreadsheet application (Excel, Google Sheets, LibreOffice Calc) or
   statistical software (R, Python/pandas, SPSS, Stata).

2. minorities_media_dataset_2023-2024.xlsx
   The same 93-row dataset as a formatted Excel workbook, with a second
   sheet ("Codebook") documenting each coded variable.

3. religious-minorities-media-codebook.pdf
   A human-readable codebook explaining every variable, its coded values,
   and the study's operational definitions (e.g. what counts as a
   "Human Developmental Story" vs. a "Religious Violence Story").

4. variable_dictionary.csv
   A machine-readable data dictionary listing each column, its data type,
   its allowed values/codes, and a short description. Intended for quick
   reference or for import into data-documentation/metadata tools.

5. README.txt / README.pdf (this file)
   An overview of the dataset, how it was built, and how to use it.


VARIABLES AT A GLANCE
-----------------------
  ID           Sequential row identifier (1-93)
  Outlet       Dawn or Nawai Waqt
  Language     English or Urdu
  Sr.          Original serial number within the outlet's own coding sheet
  Date         Publication date
  City         Dateline / reported location
  By-line      1 = Yes, 2 = No
  Class        1 = Christian, 2 = Hindu, 3 = Ahmadi, 4 = Others,
               5 = Minority Rights (general/cross-community)
  Format       1 = New story, 2 = Follow-up
  Subject      1 = Male individual, 2 = Female individual, 3 = Whole community
  Length       1 = 0-3 min, 2 = 3.1-6 min, 3 = 6.1+ min
  Angle        1 = Human development, 2 = General violence,
               3 = Religious violence, 4 = Others

Full definitions and coded values are in the PDF codebook and the
variable dictionary CSV.


KNOWN DATA NOTES
------------------
- All values were transcribed as-is from the original coding sheets (Table
  1.1 - Dawn, Table 1.2 - Nawai Waqt) used in the source research. No values
  have been reinterpreted, corrected, or re-verified against the outlets'
  live archives.
- The study's stated collection window is 1 May 2023 - 30 April 2024.
  Eight rows in the Nawai Waqt table carry dates outside that window as
  originally recorded (four in May-September 2024, and two in March-April
  2023). These are preserved exactly as coded; users doing time-bounded
  analysis may wish to filter on the intended window explicitly.
- Every Nawai Waqt row (36 of 36) is coded By-line = 2 (No by-line); no
  Nawai Waqt story in this dataset carried a named reporter credit.
- A small number of "City" values are recorded as "No data" or "-" where
  the original coding sheet did not specify a location.


CITATION
----------
Saleem, B. (2026). Dataset for Religious Minorities in Pakistan's News
Media: A Comparative Quantitative Content Analysis of Dawn English and
Nawai Waqt Urdu (May 2023-April 2024). LEDE Times.


CONTACT
---------
Bilal Saleem (SB Qureshii) - Journalist & GIS Researcher, MS Journalism (CEJ-IBA / ICFJ / Medill)
sbqureshii.media@gmail.com
LEDE Times - https://ledetimes.com

================================================================================

## **Data **
### 1980-2015
- Instituto da Conservação da Natureza e das Florestas (ICNF) database
- Years already merged (thanks to a colleague) and ready to be analysed
- Fields: 'Ano', 'Codigo', 'Tipo', 'Distrito', 'Concelho',
       'Freguesia', 'Local', 'INE', 'x', 'y', 'DataAlerta', 'HoraAlerta',
       'DataExtincao', 'HoraExtincao', 'Data1Interv', 'Hora1Interv', 'NUT',
       'AA_Povoamento', 'AA_Mato', 'AA_Agricola', 'AA_Floresta', 'AA_Total',
       'Reacendimento', 'Queimada', 'FalsoAlarme', 'Fogacho', 'Incendio',
       'Agricola', 'Causa', 'TipoCausa'

Datasets created:
- 1980-200
- 2001-2015
- Merged

### 2016-2019
- Protecão Civil
- Data to be merged, filtered by event (natureza field).
- Fields: 'Numero', 'DataOcorrencia', 'DataFechoOperacional', 'Natureza',
       'EstadoOcorrencia', 'Distrito', 'Concelho', 'Freguesia', 'Localidade',
       'Latitude', 'Longitude', 'NumeroMeiosTerrestresEnvolvidos',
       'NumeroOperacionaisTerrestresEnvolvidos', 'NumeroMeiosAereosEnvolvidos',
       'NumeroOperacionaisAereosEnvolvidos'
### 2020
- Connect to Protecão Civil via API (there are instructions)
- Preliminary reports from INCF with info of the main fires (January - October 2020):
   - Number of fires since 2010 until 2020, area burnt per year, dimension, distrito, concelho, freguesia, causa, 

2021
- Preliminary reports from INCF with info of the main fires

## **Challenges **
- Define location granularity level: Distrito, concelho, freguesia, localidade, latitude, longitude
- Ensure that data is on the same format (i.e. dates)
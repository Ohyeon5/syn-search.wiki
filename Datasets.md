# Data resources

Our primary goal of this project is to enable the 'indexed' search of chemical reactions. This means that we want to be able to search for a reaction by its name, and retrieve the reaction conditions.
LLama2 has increased it's searcherable tokens to 4096 tokens, which means our indexes cannot be too large. We will need to be selective about the data we use to build our indexes.

## Dataset: Zenodo

### [Disconnection Labelled Reaction Data](https://zenodo.org/records/7101695) 

[ChemArxiv 2022](https://chemrxiv.org/engage/chemrxiv/article-details/6328d0b8ba8a6d04fc551df7) 

### PubChem 
Rest API: https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest#section=Input
Python API wrapper: https://pypi.org/project/pymed/
Full records: https://pubchem.ncbi.nlm.nih.gov/docs/pug-view#section=Record-Summaries

Developers help: https://www.ncbi.nlm.nih.gov/pmc/tools/developers/


### USPTO (1976-2016) [original file download](https://figshare.com/articles/dataset/Chemical_reactions_from_US_patents_1976-Sep2016_/5104873/1)
The dataset is primarily in XML format, for the sake of convenience, data is transformed to json format. 
Download here: https://polybox.ethz.ch/index.php/s/Ouhbkdy4KNHuar5

SMILES of reactions from patents (reactants, products, Patent ID)
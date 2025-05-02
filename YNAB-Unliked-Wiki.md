# YNAB Unlinked
YNAB Unlinked is a tool that allows YNAB users to publish transactions to their YNAB accounts from extracts of entities that are not supported by YNAB. While YNAB allows to [import transactions from CSV files](https://support.ynab.com/en_us/file-based-import-a-guide-Bkj4Sszyo), many entities around the world do not export transactions in CSV format.

## How does it work?
YNAB Unlinked leverages the [YNAB API](https://api.ynab.com/) to import transactions from any file format from any entity. If you want to import transaction from an entity that is not supported by YNAB Unlinked, you can easily contribute to the project to add support for such entity.

YNAB Unlinked will read the file and extract the transactions in it, matching them with the ones present in the account you want to import them to. Read more about how transactions are matched in the Matching Transaction page.
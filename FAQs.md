# FAQs

## Parsing episode error but tagged `wontfix`? ([#28](https://github.com/FlandreDaisuki/dmhy-subscribe/issues/28))

This project is designed to work with scheduling (e.g. cron) originally, not a DMHY-cli.
So, the episode parser assumes that a thread should have a title and an episode number.
The OVAs and SPs that only 1 episode you found **NEED NOT** be scheduled periodly.
# Replication: Sequential Sampling by Individuals and Groups: An Experimental Study

Pellumb Reshidi, Alessandro Lizzeri, Leeat Yariv, Jimmy Chan, and Wing Suen.
The study compares how individuals and groups gather costly information before
making decisions under majority and unanimity voting rules.

## Run

In a writable copy, replace the scripts' Windows paths with the full paths to
`data/` and `output/` inside `Replication Package/Replication Package/`.

- Run the main analysis. [analysis.do in stats.camp](https://stats.camp/app?open=https%3A%2F%2Fgithub.com%2Fstats-camp%2Freplication-sequential-sampling.git&file=Replication%20Package%2FReplication%20Package%2Fdo%20files%2Fanalysis.do)
- Run the online appendix analysis. [analysis_online_appendix.do in stats.camp](https://stats.camp/app?open=https%3A%2F%2Fgithub.com%2Fstats-camp%2Freplication-sequential-sampling.git&file=Replication%20Package%2FReplication%20Package%2Fdo%20files%2Fanalysis_online_appendix.do)
- To rebuild the analysis data from Excel, run the cleaning script. It replaces
  the bundled `group_voting.dta`. [data_cleaning.do](Replication%20Package/Replication%20Package/do%20files/data_cleaning.do)

The analysis scripts use the bundled datasets. In desktop Stata, they install
`estout` and `cdfplot` from SSC. Run the appendix in an interactive session.

## Sources

[Package documentation](Replication%20Package/Replication%20Package/REPLICATION.txt) ·
[Official replication deposit](https://doi.org/10.3886/E208222V1)

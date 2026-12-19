# R and Differential Gene Expression

## 1. Getting Started with R

R is a programming language that is mainly used for statistics, analyzing data and making graphs. We used R in MiniProject 2 to look at differences in gene expression.

### Downloading R

- Download R from https://cran.r-project.org/
- Download RStudio from https://posit.co/download/rstudio-desktop/
- Make sure to install R before RStudio.

### RStudio

- Source: Where you write and save scripts.
- Console: Where you run commands and see the results.
- Environment: Shows the objects and variables you created.
- History: Shows previous commands.
- Files: Shows your files and folders.
- Plots: Where your graphs appear.
- Packages: Shows installed packages.
- Help: Gives information about functions.

## 2. Basic R Commands

### Variables

Use `<-` to assign a value to a variable.

```r
number <- 25
number
number + 10
```

### Vectors

Use `c()` to combine multiple values.

```r
x <- c(3, 4, 5, 6)
x[1]
x[3]
```

Something important to remember is that R starts counting at 1 instead of 0 like Python.

You can also create a sequence without typing out every number.

```r
x <- 1:100
```

### Statistical Functions

- `mean(x)` finds the average.
- `median(x)` finds the middle value.
- `sd(x)` finds the standard deviation.
- `var(x)` finds the variance.
- `min(x)` finds the smallest value.
- `max(x)` finds the largest value.
- `range(x)` gives the minimum and maximum.
- `summary(x)` gives basic statistics.
- `quantile(x)` calculates quantiles.
- `cor(x,y)` finds the correlation.
- `lm(y ~ x)` fits a linear regression model.

### Working Directory

```r
getwd()
setwd("path/to/folder")
list.files()
```

Make sure you are in the correct directory before trying to import your data. Otherwise R might not be able to find your files.

Another way to change your directory is through Session > Set Working Directory > Choose Directory.

### Helpful Tips

- Command + Enter runs selected code on Mac.
- Press Tab to autocomplete commands.
- Use the up arrow to find previous commands.
- Use `#` to leave notes in your code.
- Use `?mean` if you need help understanding a function.
- Capitalization matters in R.
- Give your variables names that make sense.

## 3. Installing and Loading Packages

Packages give us extra functions that are not already included in R.

### Installing Packages

```r
install.packages("tidyverse")
install.packages("ggrepel")
install.packages("gplots")
```

Some bioinformatics packages need to be installed through Bioconductor instead.

```r
install.packages("BiocManager")
BiocManager::install("edgeR")
BiocManager::install("limma")
```

### Loading Packages

Installing a package does not automatically load it. Use the library function before running your analysis.

```r
library(tidyverse)
library(edgeR)
library(limma)
library(ggrepel)
```

### What Each Package Does

- edgeR helps with filtering and normalizing gene expression data.
- limma is used for differential gene expression analysis.
- tidyverse helps organize and visualize data.
- ggrepel prevents labels from overlapping on graphs.
- gplots can be used to make heatmaps.

### Helpful Tips

- You normally only need to install a package once.
- You need to load your packages again when starting a new R session.
- If R cannot find a function, check if the correct package is loaded.
- If multiple packages fail to install, try installing them individually.
- Make sure the package names are spelled and capitalized correctly.

## 4. Importing Data and Metadata

For MiniProject 2, we used RNA sequencing data from Drosophila melanogaster to compare gene expression between different populations and temperatures.

### Files Needed

- salmon.merged.gene_counts.tsv
- dme_elev_samples.tsv

Make sure both files are in your working directory before running the code.

### Importing Gene Counts

```r
expression_data <- read.table("salmon.merged.gene_counts.tsv",
                              header=TRUE,
                              row.names="gene_name")

expression_data$gene_id <- NULL
```

- `header=TRUE` uses the first row as column names.
- `row.names="gene_name"` uses gene names as row names.
- `NULL` removes the extra gene ID column.

### Importing Sample Information

```r
sample_info <- read.table("dme_elev_samples.tsv",
                          header=TRUE,
                          stringsAsFactors=FALSE)
```

The sample information tells us which population and temperature each sample belongs to.

### Combining Population and Temperature

```r
sample_info$pop_temp <- paste(sample_info$population,
                             sample_info$temp,
                             sep="_")
```

The paste function combines the population and temperature into one column.

### Checking Your Data

```r
head(expression_data)
head(sample_info)
dim(expression_data)
colnames(expression_data)
```

### Helpful Tips

- Use `head()` to check the first few rows.
- Use `dim()` to check the number of rows and columns.
- The `$` symbol lets you access a specific column.
- Check that the samples in your count data match the order of your sample information.
- If R cannot find a file, check your working directory and file name.

## 5. Creating the DGE Object

DGE stands for differential gene expression. The DGEList function from edgeR allows us to store our gene counts and sample information in one object.

```r
DGE <- DGEList(expression_data,
               samples=sample_info$sample,
               group=sample_info$pop_temp)
```

Make sure the samples are in the same order in both files before creating this object.

## 6. Filtering and Normalization

### Filtering Genes

Some genes have very low expression and are not useful for our analysis. We can remove them using filterByExpr.

```r
keep.exprs <- filterByExpr(DGE)
DGE <- DGE[keep.exprs, keep.lib.sizes=FALSE]
```

Use `dim(DGE)` before and after filtering to see how many genes were removed.

### TMM Normalization

Normalization helps us compare samples by accounting for differences in sequencing depth and RNA composition.

```r
DGE <- normLibSizes(DGE, method="TMM")
```

TMM stands for trimmed mean of M values.

### Helpful Tips

- Make sure edgeR is loaded before running these commands.
- Filter the genes before normalizing the data.
- The Harvard tutorial uses calcNormFactors, but our professor instructed us to use normLibSizes instead.
- Normalization does not mean every sample will have the same gene counts.

## 7. MDS Plots

MDS stands for multidimensional scaling. We used MDS plots in MiniProject 2 to see how similar or different our samples were.

```r
plotMDS(DGE)
```

Samples that are closer together have more similar gene expression patterns.

### Making an MDS Plot with ggplot

```r
mds <- plotMDS(DGE, top=500, plot=FALSE,
               gene.selection="common")

mds_dataframe <- data.frame(
  sample=sample_info$sample,
  poptemp=sample_info$pop_temp,
  pc1=mds$x,
  pc2=mds$y
)

ggplot(mds_dataframe, aes(x=pc1, y=pc2, color=poptemp)) +
  geom_point(size=3) +
  geom_text_repel(aes(label=sample))
```

### Helpful Tips

- Look for samples that are far away from their group.
- Different colors make it easier to compare groups.
- An outlier should be investigated before removing it.

## 8. Design Matrix

A design matrix tells R which experimental variables we want to analyze.

### Comparing Temperature

```r
design_temp <- model.matrix(~temp, data=sample_info)
design_temp
```

### Comparing Population and Temperature

```r
design_both <- model.matrix(~population + temp,
                            data=sample_info)
design_both
```

The second design allows us to account for both population and temperature.

Use `colnames(design_both)` to check the names of the coefficients.

## 9. Differential Gene Expression Analysis

After filtering and normalizing our data, we can use limma to find genes that are differentially expressed.

### Voom

```r
vwts <- voomWithQualityWeights(DGE,
                              design=design_temp,
                              normalize.method="none",
                              plot=TRUE)
```

Voom converts gene counts into log counts per million and calculates weights based on variability and sample quality.

We use `normalize.method="none"` because we already normalized our data using TMM.

### Fitting the Model

```r
fit <- lmFit(vwts, design_temp)
fit <- eBayes(fit, robust=TRUE)
```

- `lmFit()` fits a linear model for each gene.
- `eBayes()` helps improve the reliability of statistical testing.

### Finding Differentially Expressed Genes

```r
results <- decideTests(fit)
summary(results)
```

The summary shows how many genes are upregulated, downregulated or not significantly different.

### Viewing Results

```r
topTable(fit, coef=2, number=10)
```

This shows the top 10 genes for the temperature coefficient in our model.

### Understanding the Results

- logFC shows the direction and amount of change in gene expression on a log2 scale.
- Positive logFC means higher expression relative to the reference group.
- Negative logFC means lower expression relative to the reference group.
- P.Value is the original p value.
- adj.P.Val is the adjusted p value.
- An adjusted p value below 0.05 is commonly considered significant.

### Helpful Tips

- Use `colnames(design_temp)` to check which coefficient you are analyzing.
- Use adjusted p values because we are testing thousands of genes.
- Run the commands in order since each step uses results from the previous step.

## 10. Data Visualization

### Volcano Plots

A volcano plot helps us visualize changes in gene expression and statistical significance.

```r
volcanoplot(fit, coef=2)
```

- The x axis shows log fold change.
- The y axis shows statistical significance.
- Genes on the right have positive log fold changes.
- Genes on the left have negative log fold changes.
- Genes higher up have smaller p values.

Make sure to select the correct coefficient. Coefficient 1 is the intercept in our temperature model.

### Heatmaps

Heatmaps use colors to show differences in gene expression between samples.

```r
top_genes <- topTable(fit, coef=2, number=50)

heatmap(vwts$E[rownames(top_genes), ],
        scale="row")
```

This creates a heatmap using the top 50 genes.

### Exporting Results

```r
all_genes <- topTable(fit, coef=2,
                      adjust="BH",
                      number=Inf)

write.csv(all_genes, "DGE_results.csv")
```

The write.csv function saves our results so we can open them in Excel or another program.

### Saving Plots with Code

```r
p <- ggplot(mds_dataframe, aes(x=pc1, y=pc2, color=poptemp)) +
  geom_point(size=3)

ggsave("mds_plot.png", p, width=6, height=5)
```

For base R plots like volcanoplot:

```r
png("volcano_plot.png")
volcanoplot(fit, coef=2)
dev.off()
```

### Helpful Tips

- Check which coefficient you are plotting.
- Label your graphs so they are easier to understand.
- Use adjusted p values when determining significant genes.
- Use the Export button in the RStudio Plots panel to save graphs.

## 11. Analyzing Two Factors

In MiniProject 2, we looked at both population and temperature. Using two factors allows us to account for both variables instead of only looking at temperature.

### Creating the Design Matrix

```r
population <- factor(sample_info$population,
                     levels=c("maine", "panama"))

temperature <- factor(sample_info$temp,
                      levels=c("high", "low"))

design_2factor <- model.matrix(~population + temperature)
design_2factor
```

### Running the Analysis

```r
vwts_2factor <- voomWithQualityWeights(
  DGE, design=design_2factor,
  normalize.method="none", plot=TRUE)

fit_2factor <- lmFit(vwts_2factor, design_2factor)
fit_2factor <- eBayes(fit_2factor, robust=TRUE)

summary(decideTests(fit_2factor))
```

### Viewing the Results

```r
all_genes_2factor <- topTable(fit_2factor,
                             coef="temperaturelow",
                             adjust="BH",
                             number=Inf)

head(all_genes_2factor)
```

### Helpful Tips

- Use `levels()` to check the levels of a factor.
- The first level is used as the reference group.
- Use `colnames(design_2factor)` to check coefficient names.
- Give each analysis a different variable name so you do not overwrite your previous results.
- Use `~population * temperature` if you also want to test for an interaction between the two factors.

## 12. Common Errors and Troubleshooting

### Cannot Open File

Check that you are in the correct working directory and that the file name is spelled correctly.

```r
getwd()
list.files()
```

### Could Not Find Function

Make sure you installed and loaded the package that contains the function.

```r
library(edgeR)
library(limma)
```

### Object Not Found

Make sure you created the object before trying to use it. Also check the spelling and capitalization.

### Package Installation Errors

Try installing packages individually. If install.packages does not work for edgeR or limma, use BiocManager.

### Incorrect Column Names

Use colnames to check the actual names of your columns.

```r
colnames(sample_info)
colnames(expression_data)
```

### Plus Sign in the Console

If the console shows a + instead of a >, R is waiting for you to finish your command. Check for missing parentheses or quotation marks. Press Esc to cancel the unfinished command.

### General Advice

- Run one section of code at a time.
- Read the error message before changing your code.
- Check your working directory before importing files.
- Make sure your sample information matches your count data.
- Save your script regularly.
- Do not copy example output tables into the console as commands.
- If something is not working, go back to the last step that worked.

## 13. Resources and References

### Course Materials

- BIOL 638/738 lecture slides and recordings.
- R introduction lecture.
- MiniProject 2 instructions and R scripts.

### Helpful Websites

- R Download: https://cran.r-project.org/
- RStudio: https://posit.co/download/rstudio-desktop/
- Bioconductor: https://bioconductor.org/
- R Crash Course: https://bioinformatics-core-shared-training.github.io/r-crash-course/crash-course.nb.html
- Harvard Differential Gene Expression Tutorial: https://informatics.fas.harvard.edu/resources/tutorials/differential-expression-analysis/

### MiniProject 2 Data

- Gene counts: https://informatics.fas.harvard.edu/resources/tutorials/data/salmon.merged.gene_counts.tsv
- Sample information: https://informatics.fas.harvard.edu/resources/tutorials/data/dme_elev_samples.tsv

### Research Article

Zhao et al. (2015). Parallel Gene Expression Differences between Low and High Latitude Populations of Drosophila melanogaster and D. simulans.

https://doi.org/10.1371/journal.pgen.1005184


## Checking Normalization Factors

After normalization, use the following command to check library sizes and normalization factors.

```r
DGE$samples
```

This helps us check our samples before continuing with differential gene expression analysis.


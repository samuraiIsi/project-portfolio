[Back to Project Portfolio](../../README.md)

# Vehicle Fuel Economy Explorer

**Interactive Fuel Economy Analysis**

MTCARS MPG Explorer is a Shiny application built for the Coursera Developing Data Products course. It uses R’s built-in `mtcars` dataset to explore the relationship between vehicle weight and fuel economy in miles per gallon (MPG).

## Purpose

The app lets learners select a horsepower range, transmission types and gear counts to see how those choices change the group of cars they are comparing. The filters update a scatter plot of weight versus MPG, a table of matching cars and a summary with the count and averages for MPG, horsepower and weight.

The scatter plot colours cars by transmission type and fits a linear trend to the selected cars. It shows an association within the selected sample. If fewer than two cars match the filters, the app prompts the user to broaden the selection before showing the plot.

## Technologies and Methods

- **R and `mtcars`** for the built-in dataset, descriptive statistics and a linear fit.
- **Shiny** for reactive filters, visualisation, the results table and the summary.
- **R Markdown** for the reproducible project presentation.

## Project Resources

- [Source repository and local run instructions](https://github.com/samuraiIsi/shiny-app-reproducible-pitch)
- [Documented Shiny application](https://img-mgt.shinyapps.io/mtcars-mpg-explorer/)
- [Documented RPubs presentation](https://rpubs.com/Isi/mtcars-mpg-explorer)

External access to the Shiny application and RPubs presentation remains unconfirmed. To run the app locally, open R in the source repository with Shiny installed and run `shiny::runApp()`.

# Football Predictions

Made by Amaury Tisseau and Gaspard Canevet

## Intro

During my Data Science Master at IMT Atlantique, we had to do a Data Science / Machine Learning project. We decided to work on sports bet, especially football betting. We asked ourselves if it was possible to predict the outcomes of football matches with enough accuracy to win money on betting sites.

## Starting Point

As we are french students, the league we are the most aware of is the French ligue 1. So we decided to work only on this one at first.
We found some really good datasets on Football-data.uk, with a lot of features which would be perfect to start with.
Predicting the outcome of a football game is in fact a classification problem, we only had to tell if a game is a win, a draw or a loose.

## Data processed

To train our models, we first need to have our data ready. For a football game, we cannot know in advance how many goals or shoot every team is going to score. So we chose to represent each game by the average stats over the season of both teams playing. The processed dataset would look like that

## Models

We used many different Machine learning models, but the more efficient one on this task seemed to be the Random Forest Classifier




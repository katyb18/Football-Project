# NFL Analytics | R | Classification | Sports Data Science

## Project Overview

What characteristics distinguish a successful offensive drive from an unsuccessful one in the NFL?

This project explores how offensive performance, efficiency, and game conditions relate to whether an NFL drive ends in a score. Using play-by-play data from the 2021–2023 NFL seasons, I developed and compared four machine learning classification models to identify patterns associated with scoring drives.

Individual plays were aggregated into drive-level observations, allowing for the examination of factors such as passing and rushing attempts, first downs, yards per play, turnovers, and quarterback pressure.

**Objective:** Classify completed offensive drives as scoring (touchdown or field goal) or non-scoring, and identify the features most influential in distinguishing the two outcomes.

### Data

Source: nflfastR — NFL play-by-play data

Seasons: 2021–2023

Original dataset: 149,021 plays

Original variables: 372

Unit of analysis: Offensive drive

Target variable: drive_score (Score / NoScore)

The original play-by-play data was cleaned, aggregated, and transformed into drive-level features.

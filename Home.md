# Welcome! 
Information on the various components within this repo is documented in this section.
Check out other wiki pages for information on database setup etc

# Key Components
## Reviews Summary
This section summarizes the following properties:
- Average rating 
- Total number of reviews
- Distribution of rating (bar chart) 

The subcomponents are divided into `SummaryStats` and `SummaryChart`
![reviews summary components](https://gdurl.com/YkyQ)


### SummaryStats
- Average rating is calculated based on all the ratings for the product, to the nearest 1 decimal place
   - Helper function, getAverageRating is available within this component
- Average stars 
   - Helper function, getStars (in utils folder) will return number of solid and empty stars based on input
   - Currently, only whole star ratings are available i.e. no half stars
- Total number of reviews are cited and if clicked, reviews feed will render all ratings

 
### SummaryChart
- Bar chart to visually see the breakdown of each rating
    - Renders the a gold rectangle with a width ratio that corresponds to the rating's ratio 
    - Helper function, getPercentage is available within this component. This function calculates the number of occurrence of a particular rating and divides by total number of reviews.
   
### Improvement opportunities:
- improve getStars function to enable half star ratings
- optimize for small screens


## Top positive review vs Top critical review
![top positive & critical review](https://gdurl.com/Yu1L)
- On original Google Express page, it is unclear how the top positive and critical review is being chosen
- It is assumed that there is helpfulness rating in the background (might be chosen by vendor or perhaps there's a 'like' button for each review on original site)
- A helpful_score field is created in the database and top positive & critical reviews are selected based on this criteria
- If this assumption is wrong, we have to update sort criteria for initial get request to import all reviews 
- User can click on 'show all xx positive/critical reviews' to selectively render those reviews in the feed

## Reviews Feed
![top positive & critical review](https://gdurl.com/AfEY)
- On original Google Express page, it is unclear how the top 3 reviews is chosen (not sorted by date)
- Assumption is consistent with top reviews section, it is sorted based on the 'helpful_score'
- If this assumption is wrong, we have to update sort criteria for initial get request to import all reviews (as above)
- This section will render different views if user decides to click 'total number of reviews' in the Reviews Summary section or for all positive/critical reviews in the 'Top Reviews' section

### Improvement opportunities:
- Paginify reviews to render max of 10 per page 
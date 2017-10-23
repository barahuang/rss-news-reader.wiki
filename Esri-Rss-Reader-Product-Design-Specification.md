# 🔸 Objective 🔸

The task is to build a responsive RSS news reader web app. This news feed is tailored for Esri and geo news. 
Newsfeed come from https://blogs.esri.com/esri/arcgis/feed

# 🔸 Research 🔸
This project starts with competitor analysis and audience definition.
- [Competitor Analysis](https://github.com/barahuang/rss-news-reader/wiki/Competitor-Analysis)
- [Audience Definition](https://github.com/barahuang/rss-news-reader/wiki/Audience-Definition)

# 🔸 Design Philosophy 🔸

- Simplify the process
- Help the users achieve their desired actions in the easiest and most unobstructed manner possible 

# 🔸 Key Features 🔸

- Present information with clarity and beauty
- Provide users good reading experience
- Clean and eye-catching UI 

# 🔸 Process Flow 🔸

![process flow](https://user-images.githubusercontent.com/26268868/31871089-b7062e08-b766-11e7-8452-5292cefcb790.png)

# 🔸 Wireframe 🔸

![wireframe-01](https://user-images.githubusercontent.com/26268868/31874916-89848564-b780-11e7-8fe2-b1c1192cbb64.jpg)
![wireframe-02](https://user-images.githubusercontent.com/26268868/31874917-89d051ba-b780-11e7-8206-f16a7edfb4a5.jpg)

# 🔸 MockUps 🔸

### For Browser

![scnsbrowser](https://user-images.githubusercontent.com/26268868/31874158-a2de6272-b77c-11e7-8221-4a172fee1111.jpg)
![scrdbrowser](https://user-images.githubusercontent.com/26268868/31874160-a356ee9a-b77c-11e7-9a1d-611e374478d9.jpg)

### For Pad
![scnspad](https://user-images.githubusercontent.com/26268868/31874164-a8489548-b77c-11e7-8fbe-4f945185fa6c.jpg)
![scrdpad](https://user-images.githubusercontent.com/26268868/31874165-a8dad9c6-b77c-11e7-8e27-16e8a6d1efe2.jpg)

### For Phone
![scnsphone](https://user-images.githubusercontent.com/26268868/31874171-acc0903a-b77c-11e7-9d8a-bf47dd6f13bd.jpg)
![scrdphone](https://user-images.githubusercontent.com/26268868/31874172-ad037684-b77c-11e7-8542-37b7a52401c8.jpg)

-------

# 🔸 Client-Side Implementation 🔸

## Development Libraries
1. React
2. React-router-dom
3. Anime.js
4. Timeago.js

## UI implementation   
### Card
1. - Problem: Some articles don't have any images. So when using article's image as card's background, the background of the card could be blank. 
   - Solution: Create a color palette with some Add a random color overlay layer on the top of the image. The page looks good even there's no image presented. 

  ![card implementation](https://user-images.githubusercontent.com/26268868/31872453-06065fc8-b771-11e7-9f70-518371369e5e.jpg)

2. - Problem: Article's information such as title and tags are inside of a card, it covers the article's image. So Users don't have a chance to see the picture before they read the article.
   - Solution: Use hovering effect. When users hover over the card, they will see the image of this article. If the article doesn't have an image, a grey block will show up. 

  ![card animation](https://user-images.githubusercontent.com/26268868/31872741-31ffd300-b773-11e7-9204-c38724fca677.gif)

### Tags

- Problem: Some article has lots of tags. If display all of them on the card, it would create a messy reading experience. 
- Solution: Only allow 10 tags to be displayed on a card. Therefore users have a chance to know what this article is about based on those 10 tags. In the reading page, only one line of tags can be displayed. The rest of the tags will be shown by a hover effect.

![tab-hover](https://user-images.githubusercontent.com/26268868/31872880-55b583f2-b774-11e7-8500-e6ce18db0920.gif)

### Responsive Design
5 major breakpoints are used to make the app responsive.

| Device | Break Point|
|---------|------------|
| Phone |max-width: 414px|
| Tablets (Portrait) | (max-width: 768px) and (min-width: 415px) |
| Tablets (Landscape) / Desktop| (max-width: 1024px) and (min-width: 769px)  |
| Desktop HD | (max-width: 1440px) and (min-width: 1025px) |
| Desktop Super HD (4k/5k) | (min-width: 1441px)|

### Empty State
An empty state page will show up when a user has never bookmarked a page.
![empty](https://user-images.githubusercontent.com/26268868/31874498-70c20de6-b77e-11e7-9b7f-7adba51bd276.jpg)

### Other Animations
#### Header Animation
![header animation](https://user-images.githubusercontent.com/26268868/31872985-209ee87e-b775-11e7-813e-02df87a970a2.gif)

#### Bookmark Animation
![book mark animation](https://user-images.githubusercontent.com/26268868/31875639-e2e5ce12-b783-11e7-9495-3339fc2b47ff.gif)

## Feature Implementation
### Local Storage
- Created two storages 
  1. `previousList` to save all the feeds that have been fetched.
  2. `favoriteList` to save a user's bookmarked feeds.

- Favorite
  1. When a user clicks on the bookmark, the current feed will be prepended to `favoriteList`. 
  2. When a user clicks on bookmark again, the current feed will be removed from `favoriteList`.

- Get News Updates
  1. When the user first loads the app, all the fetched feeds would be added to `previousList`.
  2. When the user loads the app again, compare the newly fetched feeds with `previousList`. The new feeds, if any, would be prepended to `previousList`.


# 🔸 Server-side Implementation 🔸
### Development Libraries
1. Cors
2. Express
3. Body-parser
4. Rss-parser
5. Pm2

### Server-side Implementation
Because there's a CORS issue, I created a Node.js server in order to fetch data. 
1. Fetch data from RSS source
2. Parse the data to JSON
3. Response to client-side request with parsed JSON

## Bugs
Because this is a single page application with React Router, a 404 error may occur when a non-index page is refreshed. Potential solution: https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md#serving-apps-with-client-side-routing
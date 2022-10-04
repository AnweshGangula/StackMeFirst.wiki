Other than what you see automatically reflect on the answer (like green border answers/comments), the primary feature of the plugin is the popup screen which lists all the relevant links and information together. Below is a screenshot and its feature list - for a sample question based on my account and interactions:

[<img src="https://github.com/AnweshGangula/StackMeFirst/blob/main/Assets/Screenshots/Popup%20Instructions.png" alt="Screenshot of Popup window of 'Stack Me First' plugin" width="300"/>](https://github.com/AnweshGangula/StackMeFirst/blob/main/Assets/Screenshots/Popup%20Instructions.png)

### Default features (no OAuth)

The points highlighted in orange are default features available for you (considering that you are logged in to StackOverflow.com in your browser)

1.  This is the Plugin Icon which has a text hint showing the number of Answers & Comments submitted by me.
    - 2A,4C - indication `2 Answers` & `4 Comments`
2.  `n` answer/s posted by you - This is the list of answers posted by me for the current question and their respective links
    - clicking on the link will scroll the respective answer into view.
    - [Answers reference image][4]
3.  `n` comment/s posted by you - This is the list of comments posted by me for the current question and their respective links
    - clicking on the link will scroll the respective answer into view.
    - [Comments reference image][7]
4.  User Preferences - These are the user preferences which you can set to enable or disable respectively.
    - You can also set the same preferences from the options window as well by
      - Chrome/Edge - right-clicking on the plugin icon > Extension options
      - Firefox - right click > manage extension > (addon page) three dots ... > Options
5.  When you open any question that is posted by you, you'll see this badge in the popup indicated you are the author - with a link to sroll to the question at the top.
6.  In some cases, you might notice a suffix attached to a answer/comment link called `(hidden)`. This means that the

    - respective answer is present in the other pages - when there are lots of answers to a question OR
    - respective comment is hidden under "show more comments"
    - [Comments reference image][7]

    So clicking on these links will open a new page navigating you to the respective comment/answer

### Oauth Features

> Other than the features mentioned above, you can also get enhanced insights & features by authenticating the plugin to read additional information using [StackExchange API][8]. Below are the related features

7.  Login/Logout button - This login button opens a new window which prompts you to login to StackOverflow using your preferred option.
8.  Profile Picture - Once you're logged in successfully, your profile picture from StackOverflow will be displayed, indicating that the plugin now has enhanced features.
9.  `n` linkq/s ... - this is a list of linked question where you
    1.  a. have upvoted the respective question _(no highlight)_ OR
    2.  b. have bookmarked (_previously called favorite_) the respective question _(highlighted in yellow with a star)_ OR
    3.  c. are either **the author** of the respective question _(highlighted in green)_ OR
    - [Linked Questions reference image][6]


[4]: https://github.com/AnweshGangula/StackMeFirst/blob/main/Assets/Screenshots/Highlight_Sort%20answers.png
[6]: https://github.com/AnweshGangula/StackMeFirst/blob/main/Assets/Screenshots/Highlight%20Linked%20Questions.png
[7]: https://github.com/AnweshGangula/StackMeFirst/blob/main/Assets/Screenshots/Highlight%20comments.png
[8]: https://api.stackexchange.com/docs
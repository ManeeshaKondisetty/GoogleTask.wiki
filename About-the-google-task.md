Welcome to the GoogleTask wiki!\
\
In this Task, I have enhanced the static web page provided, with icons images and also made it user friendly.\
\
![](https://github.com/ManeeshaKondisetty/GoogleTask/blob/main/WikiDocs/Screen1.png)

 \
I have inserted the notification bell icon from google's branded icons link.We can identify the icon using the positioning and sizing tags where can can give the coordinates of height and width.

`#notif-icon {`\
  `background-image: url("https://ssl.gstatic.com/gb/images/i2_2ec824b0.png");`\
  `width: 30px;`\
  `height: 30px;`\
  `background-position: -460px -0px;`\
  `background-size: 528px 68px;`\
  `}`\
\
To display the logged in user's image in a circle I have used the `border-radius` tag from css to place the image in a circle.

Coming on to the thumbnails to display the recently closed tabs, I have coordinated them in rows and columns in order to display them uniformly.
As the images are flexible to be displayed in various dimensions, I have used the `flex` property to display the thumbnails\
\
All the icons and images being displayed are clickable. Hence, user friendly!\
Source code for the same can be found below.\
HTML: [Source code](https://github.com/ManeeshaKondisetty/GoogleTask/blob/main/index.html) \
CSS: [Source code](https://github.com/ManeeshaKondisetty/GoogleTask/blob/main/style.css)
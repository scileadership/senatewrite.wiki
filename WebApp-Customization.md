# Directory
Everything related to appearances is in the public directory.

# index.html
This is the HTML page for the app, it uses Google's Material UI. It works just like any other HTML page. The Material UI uses Angular, you can find info about that here: [Angular Material](https://material.angularjs.org/latest/)
## Letter writing instructions
You may notice that the same instruction text appears in three places in this file, right above the letter text selection/editing boxes. They should all be populated. The form uses Angular's Material Cards. On desktops, the cards for each senator render side-by-side. It looks weird to have the identical instructions appear next to each other in the two cards. Instead, these aren't shown and instead the instructions are shown above. On mobile devices, the instructions above the cards isn't shown, and instead the instructions are shown on the cards. 

# style.css
This is a pretty standard stylesheet. There are a additional stylesheets in /public/lib. These are from Angular, and style.css preempts them. If you're planning on just importing your css from your website, it will probably need some tweaking as Angular does have some atypical objects and classes. 
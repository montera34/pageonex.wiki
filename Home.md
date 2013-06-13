This is the wiki for PageOneX. We'll use this to document everything related to the project.

Help us document the project!

## User
### Export data to .ods
From the display view it is possible to export to a multiple sheet .ods file.
The first sheet contains the total average per day and topic. The other sheets contain the same data per newspaper.
The first column of every sheet is a number. If you format the cell to "date format" it will render the date.

### Use keyboard shortcuts to make some actions while coding:
+ ← = previous image
+ → = next image
+ n = nothing to code


### Tutorial: How to use PageOneX
![Tutorial PageOnex in Spanish](http://image.slidesharecdn.com/pageonex-130215184518-phpapp02/95/slide-1-638.jpg?1360975658)

Tutorial in slides in Spanish about [How to use PageOneX](http://www.slideshare.net/contrapunto/tutorial-pageonex) by Anibal Rossi (in Spanish).

## Developer
### Controlling pagination: number of threads in /threads index:
Change the value of `self.per_page = 20` in app/models/threadx.rb

The pagination is made using`will_paginate gem` and the styling with 'bootstrap-will_paginate'.

### How to update the list of newspapers available from Kiosko.net?

First you need to run the scraperm it will check all the newspapers available in kiosko.net and will write the new found ones in public/kiosko_scraped.csv

     rake scraping:update_media['public/kiosko_scraped.csv']

Then you need to update the list of newspapers into the data base:

    rake scraping:update_media

### Switch between embedding image files from kiosko.net or storing locally
Change value to false at config/initializers/application.rb:

`Pageonex::Application.config.use_local_images = true`

### Granting admin privileges ###
From the console (replace user@domain.com with the user's email). The console should be run in production mode.

`RAILS_ENV="production" rails console`

Once inside the console, run the following:

    User.find_by_email('user@domain.com').update_attribute :admin, true

### Prevent certain user names from being used ###

To add invalid usernames, just modify the list in the ok_username method of app/models/user.rb.

### Debugging Tips

If you want to try and get all the images for a thread again:

    Threadx.find_by_thread_name([slug]).scrape_all_images true

### Padding for grid of images in display

You can edit it in [line 141 of the threadx model](https://github.com/numeroteca/pageonex/blob/master/app/models/threadx.rb#L141)


### Forcing  to rescrape all the images for a thread
Open rails console:

     rails console production

An once inside:

     Threadx.find_by_thread_name([slug]).scrape_all_images true
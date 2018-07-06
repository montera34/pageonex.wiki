This is the wiki for PageOneX. We'll use this to document everything related to the project.

Help us document the project!

We have divided this wiki in two sections:
* [PageOneX for users ](/numeroteca/pageonex/wiki#pageonex-for-users)
* [PageOneX for developers](/numeroteca/pageonex/wiki#pageonex-for-developers)
  * [Installation guide](/numeroteca/pageonex/wiki#installation-guide)

## PageOneX for users

### How to use it

To start coding you must:

1. Sign up in [PageOneX.com](http://pageonex.com)
2. Create a thread
  + title
  + description
  + period: start and end date (we suggest to start short, 1 week, and then edit and make the thread larger)
  + select newspapers
  + topics (themes you want to code) and related color and description [you can edit and add more later]
3. Code, that means drawing areas on top of the front page images.
4. Display. PageOneX will display the data visualization with all the front pages and drawn areas and the bar chart on top of it.

### Export data to a spreadsheet (.ods format)
From the display view it is possible to export to a multiple spreadsheet .ods file.
Each of the sheets in the exported document contains the coverage per day per topic per newspaper.
The first column of every sheet is a number. If you format the cell to "date format" it will render the date in human readable format. 

### Export thread to an image
From the display view it is possible to export to a jpg file.
First you have to select the numbers of pixels you want for the width of your final image. To start with, 1200px is a good size, so just type "1200" without the ". 
You have two options:
+ .jpg, downloads an image (it is crashing for big images, so better use the .zip option)
+ .zip, downloads a zip folder with many files: two images per topic (just the areas and the areas an the front pages) + the composite image + just the newspaper images without the highlighted areas.

### Use keyboard shortcuts to make some actions while coding:
+ ← = previous image
+ → = next image
+ n = nothing to code


### Tutorial: How to use PageOneX

#### Slides
[![Tutorial PageOnex in Spanish](http://image.slidesharecdn.com/pageonex-130215184518-phpapp02/95/slide-1-638.jpg?1360975658)](http://www.slideshare.net/contrapunto/tutorial-pageonex)

Tutorial in slides in Spanish about [How to use PageOneX](http://www.slideshare.net/contrapunto/tutorial-pageonex) by Anibal Rossi (in Spanish).

##### Videos

[![Video tutorial PageOneX in Spanish](http://img.youtube.com/vi/xSo6pe_IcbQ/0.jpg)](http://www.youtube.com/watch?v=xSo6pe_IcbQ)

Video tutorial: [How to use PageOneX (Spanish) | Cómo funciona PageOneX](http://www.youtube.com/watch?v=xSo6pe_IcbQ).

[![Video tutorial PageOneX in Spanish](http://img.youtube.com/vi/pfhKqnA4R1s/0.jpg)](https://www.youtube.com/watch?v=pfhKqnA4R1s)

Video tutorial: [How to create a thread in PageOneX | Cómo crear un hilo en PageOneX](https://www.youtube.com/watch?v=pfhKqnA4R1s).

## PageOneX for Developers

### Data Model

![data model](http://blog.pageonex.com/wp-content/uploads/sites/30/2013/02/130213_data-model-edd.png)

See more updated information about the data model: 
https://docs.google.com/presentation/d/1SnppQJLucy4OuTZ19oK94Q6S5tZY79TLEUvh3ljQlYs/edit#slide=id.ge24130b_0_0

### Installation guide
How to deploy PageOneX locally or in your own server.

Note: You will need to have postgresSQL installed for the development environment, and mySQL for production environment.
You can avoid production environment by `bundle --without production`

1. Manage ruby versions via RVM (ruby version manager): https://rvm.io/rvm/install/

2. Use RVM to get ruby 1.9 and make it the default with RVM (https://rvm.io/rubies/installing/):

  `rvm install 1.9.3`

Then force to use version 1.9.3:

  `rvm use 1.9.3`


3. Install bundler for good package management (http://gembundler.com):

  `gem install bundler`

4. Grab the PageOneX code from github:
  https://github.com/numeroteca/PageOneX

  `git clone git@github.com:numeroteca/pageonex.git`

It will generate a directory called 'pageonex'. 

5. Go to the directory you cloned the code into `cd pageonex`, and install all the gem dependencies listed in the Gemfile:

Install bundler:

  `gem install bundler`

then

  `bundle install`

6. Set up the development sqlite database:

  `rake db:migrate`

7. Load the media (newspaper data) to the database: 

    `rake scraping:update_media`

8. Run the server:

  `rails server`
You should be able to hit http://localhost:3000 and see something.

#### To install make a Heroku install
You will need to add to these gems to the Gemfile:
```ruby
gem 'rails_12factor'	# Heroku logging y servir assets (without this it doesn't serve images, css…)
gem 'thin'
gem 'nokogiri' 
```
Then you need to ```bundle install``` and push again to Heroku.

#### Install in Debian Squeeze ####
```bash
apt-get install ruby
apt-get install rubygems
apt-get install rails
apt-get install imagemagick
apt get install libmagick-dev
apt-get install libmagickwand-dev
apt-get install libxslt-dev libxml2-dev
apt-get install libpq-de
mysql2
curl -L https://get.rvm.io | bash -s stable
gem install bundler
```

### Controlling pagination: number of threads in /threads index:
Change the value of `self.per_page = 20` in app/models/threadx.rb

The pagination is made using `will_paginate gem` and the styling with 'bootstrap-will_paginate'.

The default order of the threads is set at `default_scope order('created_at DESC')` in app/models/threadx.rb

### How to update the list of newspapers available from Kiosko.net?

First you need to run the scraper, it will check all the newspapers available in kiosko.net and will write the new found ones in public/kiosko_media_list.csv

     rake scraping:update_media['public/kiosko_media_list.csv']

Then you need to update the list of newspapers into the data base:

    rake scraping:update_media

### Switch between embedding image files from kiosko.net or storing locally
Change value to false at config/initializers/application.rb:

`Pageonex::Application.config.use_local_images = true`

For Heroku: This is useful when the sever where the PageOneX is deployed has not much space. It will embed the images from kiosko.net

### Granting admin privileges ###
From the console (replace user@domain.com with the user's email). The console should be run in production mode if you are using a production environment:

`RAILS_ENV="production" rails console`

or in development:

`RAILS_ENV="development" rails console`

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

And once inside:

     Threadx.find_by_thread_name([slug]).scrape_all_images true
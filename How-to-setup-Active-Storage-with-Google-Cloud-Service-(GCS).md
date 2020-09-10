# Active storage Setup :
rails active_storage:install
rails db:migrate

# Added in /app/model/business.rb
  has_one_attached :business_photo

# Added in /app/model/item.rb
  has_one_attached :item_photo

# We can use the boolean tests :
* business.business_photo.attached?
* item.item_photo.attached?

# In the views, we upload a document -here a picture- with : 
* <%= form.file_field :item_photo %>
* <%= form.file_field :business_photo %>

# Then we catch the download document in the active storage controller with params : 
* business.business_photo.attach(params[:business_photo])
* item.item_photo.attach(params[:business_photo])


# [We followed this Medium article:](https://medium.com/@pjbelo/setting-up-rails-5-2-active-storage-using-google-cloud-storage-and-heroku-23df91e830f8)

## From GCS website: created a new project, a new storage, and credentials:

* Project name: **happy-minute**

* Bucket name: **happy-minute-test**

* Placed credentials under /config/secrets/ and named the file happy.json

# Added to Gemfile:
* gem "google-cloud-storage", "~> 1.11", require: false

* # **Optional** updated config/environments/development.rb 
* We can set : config.active_storage.service = :google_dev
* But we keep : config.active_storage.service = :local

* # Updated config/environments/production.rb
* Instead of config.active_storage.service = :local
* config.active_storage.service = :google
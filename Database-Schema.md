## users

* t.integer `id`, null: false
* t.string `email`, null: false
* t.string `name`, null: false
* t.string `image_url`
* t.string `location`, null: false
* t.string `website`
* t.text `profile_description`
* t.string `password_digest`, null: false
* t.string `session_token`, null: false
* add_index :users, :email, unique: true
* add_index :users, :session_token, unique: true
has_many :project_proposals
has_many :supporting_projects
has_many :watching_projects        

## projects
* t.integer `id`, null: false
* t.string `title`, null: false
* t.string `category`, null: false
* t.integer `creator_id`, null: false
* t.text `description`, null: false
* t.string `image_url`
* t.integer `funding_goal`, null: false
* t.integer `amount_pledged`
* t.date `due_date`, null: false
add_index :projects, :creator_id     
belongs_to :creator, foreign_key: :creator_id      
has_many :backers      
has_many :watchers       

## pledges
* t.integer id, null: false
* t.integer supporter_id, null: false
* t.integer project_id, null: false
belongs_to :supporter, foreign_key: :supporter_id     
belongs_to :project, foreign_key: :project_id      

## bookmarks
* t.integer id, null: false
* t.integer watcher_id, null: false
* t.integer project_id, null: false
belongs_to :watcher, foreign_key: :watcher_id     
belongs_to :project, foreign_key: :project_id      
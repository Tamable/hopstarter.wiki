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
has_many :comments              

## projects
* t.integer `id`, null: false
* t.string `title`, null: false
* t.integer `category_id`   
* t.integer `collection_id`, null: false    
* t.integer `creator_id`, null: false 
* t.text `description`, null: false
* t.string `image_url`
* t.integer `funding_goal`, null: false
* t.integer `amount_pledged`
* t.boolean `reward_offered`
* t.date `due_date`, null: false         
add_index :projects, :creator_id      
belongs_to :creator, foreign_key: :creator_id    
belongs_to :category, foreign_key: :category_id    
belongs_to :collection, foreign_key: :collection_id       
has_many :backers       
has_many :watchers  
has_many :rewards
         

## categories
* t.integer `id`, null: false   
* t.string `name`, null: false         
* t.integer `parent_category_id`     
has_many :projects     

## collections
* t.integer `id`, null: false
* t.string `name`, null: false      
has_many :projects    

## pledges
* t.integer `id`, null: false
* t.integer `supporter_id`, null: false
* t.integer `project_id`, null: false   
* t.integer `reward_id`   
belongs_to :supporter, foreign_key: :supporter_id        
belongs_to :project, foreign_key: :project_id     
has_one :reward_id (must be limited to one per supporter per project)      

## rewards
* t.integer `id`, null: false
* t.integer `project_id`, null: false
* t.integer `pledge_amount`, null: false   
* t.string `title`, null: false
* t.text `description`, null: false
* t.string `item_name`, null: false
* t.boolean `digital_item`, default: false
* t.string `estimated_delivery_month`
* t.integer `estimated_delivery_year`
* t.boolean `limited_availability`, default: false
* t.integer `backer_limit`
* t.string `ship_to_countries` (options include: worldwide, not applicable)
* t.integer `shipping_cost`     
belongs_to :projects      
         
***    
BONUS
     
## bookmarks
* t.integer `id`, null: false
* t.integer `watcher_id`, null: false
* t.integer `project_id`, null: false          
belongs_to :watcher, foreign_key: :watcher_id     
belongs_to :project, foreign_key: :project_id   

## comments
* t.integer `id`, null: false
* t.integer `project_id`, null: false
* t.integer `commenter_id`, null: false        
belongs_to :project, foreign_key: :project_id    
belongs_to :commenter, foreign_key: :commenter_id       
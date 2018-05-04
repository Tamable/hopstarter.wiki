{  
  entities: {   
    projects: {    
      1: {   
        id: 1,   
        title: "Flamingo Sanctuary Cleanup",   
        categoryId: 1,    
        creatorId: 34,   
        description: "Please help our efforts to remove waste material from the...",   
        fundingGoal: 30000,   
        amountPledged: 10000,   
        dueDate: 31 July 2018,
        imageUrl: "https://someimagewebsite.com/image/2837752364192",    
        supporterIds: [23, 49, 52, 76, 78, 81, 90, 93,....]     
      },   
    },   
    Categories: {  _(merge into projects?)_
      1: {    
        id: 1,      
        name: "Art",     
        projects: [2, 5, 17, 31]       
      },             
      2: {    
        id: 2,    
        name: "Fashion",    
        projects: []    
      },    
      3: {    
        id: 3,    
        name: "Film & Video",     
        projects: []    
      },   
      4: {   
        id: 4,      
        name: "Food",       
        projects: [],     
      },     
      5: {      
        id: 5,     
        name: "Journalism",     
        projects: [],      
      },    
      6: {   
        id: 6,    
        name: "Music",     
        projects: [],
      },      
      7: {     
        id: 7,    
        name: "Photography",    
        projects: [],   
      },  
      8: {
        id: 8,
        name: "Publishing",
        projects: [],
      },    
    },   
    users: {    
      1: {      
        id: 1,      
        email: flamingolove@gmail.com,      
        imageUrl: "https://someimagewebsite.com/image/2728391783491",           
        createdProjectIds: [8, 23, 56],     
        bookmarkedProjectIds: [5, 12, 83],          
        supportingProjetIds: [30, 65, 91, 117]           
      },         
    },          
  },        
  ui: {     
    loading: true/false,    
    sorting: ?,   
    pagination: ?        
  },      
  errors: {        
    login: ["Incorrect username/password combination"],    
            
  }        
  session: {       
    currentUserId: 87      
  }      
}      
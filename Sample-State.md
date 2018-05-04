{  
  entities: {   
    projects: {    
      1: {   
        id: 1,   
        title: "Flamingo Sanctuary Cleanup",   
        SubCategoryId: 1,    
        creatorId: 34,   
        description: "Please help our efforts to remove waste material from the...",   
        fundingGoal: 30000,   
        amountPledged: 10000,   
        dueDate: 31 July 2018,
        imageUrl: "https://someimagewebsite.com/image/2837752364192",    
        supporterIds: [23, 49, 52, 76, 78, 81, 90, 93....]     
      },   
    },   
    SubCategories: {  _(merge into projects?)_
      1: {    
        id: 1,      
        name: "Wildlife Conservation",     
        projects: [2, 5, 17, 31]       
      },             
      2: {    
        id: 2,    
        name: "Oceans",    
        projects: []    
      },    
      3: {    
        id: 3,    
        name: "Climate",     
        projects: []    
      },  
      4: {
        id: 4,      
        name: "Forests",       
        projects: []      
      }    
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
    loading: true/false       
  },     
  errors: {        
    login: ["Incorrect username/password combination"]        
  }        
  session: {       
    currentUserId: 87      
  }      
}      
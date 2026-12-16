<template>
  

  <div v-if="!isLoggedIn" class="container">
    <h2> Login Box</h2>
    <br>
    <form @submit.prevent="login"> 

        <div> 
          <label> Password: </label>
          <input type="password" v-model="password" required/>

        </div>

      <button type="submit"> Login </button>
    </form>
    <p v-if="errorMessage" class="error"> {{ errorMessage }}</p>
  </div>

  <div v-if="isLoggedIn" class="container-fluid success">

    <h2> Login Successful</h2>
    <p> You have successfully logged in</p>
    <h2> Books </h2>
    <div class="row row-cols-3">
      <div v-for="(book, index) in books" :key="index" class="bookInformation">
        <div class="col" :class="getBookStatus(book)">
          {{ book.title }} - Year-> {{ book.year }}
        </div>
      </div>
    </div>

  </div>
  
 
</template>

<script>

  


export default {
  name: 'App',

  data(){
    return{
       books : [],
       password: 'cardinals',
       isLoggedIn: false,
       errorMessage:''

    }
  },
  methods: {
    


     async login(){
          const res= await fetch("https://cis255.vercel.app/api",{

            method: 'POST',
            headers:{
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({ password: this.password })

          });

          // console.log(res);
          if(res.ok){
            
            const data = await res.json();
            this.books = data.books;
            console.log(this.books);

            this.isLoggedIn= true; 
            this.errorMessage='';
          }else{
            const error = await res.json()
            this.errorMessage = error.message || 'Login failed. Please try again.';
          }



     },
     getBookStatus(book){
      return book.published ? 'published' : 'unpublished';
    }
    
  }

}

</script>
<style>

@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300&display=swap');


* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}


body {
  font-family: 'Montserrat', sans-serif;
  background-color:rgb(153, 152, 152);
}


.container {
  max-width: 400px;           
  margin: 30px auto;          
  overflow: auto;             
  min-height: 300px;          
  border: 0.3em solid black;  
  padding: 30px;              
  border-radius: 5px; 
}


div {
  margin-bottom: 0.5em;
}


input {
  width: 100%;                
  padding: 10px;              
  margin: 10px 0;             
  border: 1px solid #ddd;     
  border-radius: 4px;         
}


button {
  width: 100%;                
  padding: 10px;              
  background-color: #4CAF50; 
  color: white;
  border: none;
  border-radius: 4px;                                     
  cursor: pointer;            
  font-size: 16px;            
}


button:hover {
  background-color: #45a049;  
}


.error {
  color: red;                 
  margin-top: 10px;           
}



.bookInformation {
  background-color: rgb(153, 152, 152);  
  padding: 10px;                       
  margin-bottom: 10px;       
}
.col{
  border: 1px solid black;
}
h2{
text-align: center;
}
p{
  text-align: center;
}
.published{
  background-color: rgb(7, 227, 7);
}
.unpublished{
  background-color: rgb(255, 59, 59);
}
.row{
  background-color: rgb(153, 152, 152);
}
.success{
  background-color: rgb(153, 152, 152);
  padding: 20px;
  border-radius: 5px;
}
</style>
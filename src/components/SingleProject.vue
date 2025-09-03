<template>
  <div class="project" :class="{complete:project.complete}">
    <div class="flexing">
      <div @click="showDetail=!showDetail">
        <h3>{{ project.title }}</h3>
      </div>
      <div>
        <i class="fas fa-trash" @click="deleteProject"></i>
        <router-link :to="{name:'editProject',params:{id:project.id}}">
          <i class="fas fa-pencil-alt"></i>
        </router-link>
        <i class="fas fa-check" @click="completeProject"></i>
      </div>
      
    </div>
    <p v-if="showDetail">{{ project.detail }}</p>
  </div>
</template>

<script>
export default {
  props:['project'],
  data(){
    return{
      showDetail:false,
      api:'http://localhost:3000/projects'
    }
  },
  methods:{
    deleteProject(){
      let deleteRoute = this.api+"/"+this.project.id;
      fetch(deleteRoute,{method:"DELETE"})
      .then(()=>{
        this.$emit("delete",this.project.id)
      })
      .catch((err)=>{
        console.log(err);
      })
    },
    completeProject(){
      let updateCompleteRoute = this.api+"/"+this.project.id;
      fetch(updateCompleteRoute,{
        method: "PATCH",
        header: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify(
          {
            complete: !this.project.complete
          }
        )
      })
      .then(()=>{
        this.$emit("complete",this.project.id);
      })
      .catch((err)=>{
        console.log(err);
      })
    }
  }
}
</script>

<style>
.project{
  padding:20px;
  background-color:antiquewhite;
  margin:10px;
  border-left:4px solid crimson;
  border-radius:8px;
}

h3{
  color:indigo;
  cursor:pointer;
}

.flexing{
  display:flex;
  justify-content:space-between;
  align-items:center;
}

i{
  margin-left:10px;
}

i:hover{
  color:darkgray;
  cursor:pointer;
}

.complete{
  border-left-color:green;
}

</style>
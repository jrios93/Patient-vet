<script setup>
import {ref,reactive, onMounted, watch}from 'vue'
import {uid} from 'uid'

import Header from './components/Header.vue'
import Form from './components/Form.vue'
import Patient from './components/Patient.vue'

const patients = ref([])
const patient = reactive({
  id:null,
    name:'',
    owner:'',
    email:'',
    discharge:'',
    symptom:''
})

watch(patients,()=>{
  saveLocalStorage()
},{deep:true})

onMounted(()=>{
  const patientList = localStorage.getItem('patients')
  if(patientList){
    patients.value = JSON.parse(patientList)
  }
})


const saveLocalStorage = ()=>{
  localStorage.setItem('patients',JSON.stringify(patients.value))
}
const savePatient = ()=>{
  if(patient.id){
    const {id} = patient
    const i = patients.value.findIndex((patientState)=> patientState.id == id)
    patients.value[i] = {...patient}
  }else{
    patients.value.push({...patient,id:uid()})
   
  }
   Object.assign(patient,{
      name:'',
      owner:'',
      email:'',
      discharge:'',
      symptom:'',
      id:null
    })
}

const updatePatient = (id)=>{
  const patientEdit = patients.value.filter((p)=> p.id == id)[0]
  Object.assign(patient,patientEdit)
}

const deletePatient = (id)=>{
  patients.value = patients.value.filter((p)=> p.id !== id)


}



</script>

<template>
  <div class="container mx-auto mt-20">
    <Header/>
    <div class="mt-12 md:flex">
      <Form
      @save-patient="savePatient"
      v-model:name="patient.name"
      v-model:owner="patient.owner"
      v-model:email="patient.email"
      v-model:discharge="patient.discharge"
      v-model:symptom="patient.symptom"
      :id="patient.id"
      />
      <div class="md:w-1/2 md:h-screen overflow-y-scroll">
        <h3 class="font-black text-3xl text-center">Administra tus Pacientes</h3>
        <div v-if="patients.length>0">
              <p class="text-lg mt-5 text-center mb-10"> Información de  <span class="text-indigo-600 font-bold">Pacientes</span></p>
          <Patient v-for="patient in patients" :patient="patient" @update-patient="updatePatient" @delete-patient="deletePatient"/>
        </div>
        <p v-else class="mt-20 text-2xl text-center">No Hay Pacientes</p>
      </div>


    </div>
  </div>
</template>

<style scoped>

</style>

<script  setup>
import{computed, reactive} from 'vue'
import Alert from './Alert.vue'



const emit = defineEmits(['save-patient','update:name','update:owner','update:email','update:discharge','update:symptom'])

const alert = reactive({
    type:'',
    messages:''
})

const props = defineProps({
    id:{
        type:[String,null],
        required:true

    },
    name:{
        type:String,
        required:true
    },
    owner:{
        type:String,
        required:true
    },
    email:{
        type:String,
        required:true
    },
    discharge:{
        type:String,
        required:true
    },
    symptom:{
        type:String,
        required:true
    }
})

// Funcion helper para mostrar alertar con auto-ocultado
const showAlert = (message,type)=>{
    alert.messages = message
    alert.type = type

    setTimeout(()=>{
        alert.messages=''
        alert.type=''
    },3000)
}

const validate = ()=>{
    if(Object.values(props).includes('')){
        showAlert('Todos los campos son obligatorios','error')
        return
    }
    emit('save-patient')
    showAlert('Paciente Almacenado Correctamente','success')

}

const isEditing = computed(()=>{
    return props.id

})
</script>

<template>
    <div class="md:w-1/2">
        <h2 class="font-black text-3xl text-center">Seguimiento Pacientes</h2>
        <p class="text-lg mt-5 text-center mb-10"> Añade Pacientes y <span class="text-indigo-600 font-bold">Adminístralos</span></p>
        <Alert v-if="alert.messages" :alert="alert"/>
        <form class="bg-white shadow-md  rounded-lg py-10 px-5 mb-10" @submit.prevent="validate">
            <div class="mb-5">
                <label for="mascota" class="block text-gray-700 uppercase font-bold">Nombre Mascota</label>
                <input  id="mascota" type="text" placeholder="Nombre de la mascota" class="border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" :value="name" @input="$emit('update:name',$event.target.value)" />
                
            </div>
            <div class="mb-5">

                <label for="propietario" class="block text-gray-700 uppercase font-bold">Nombre de Propietario</label>
                <input id="propietario" type="text" placeholder="Nombre del propietario" class="border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" :value="owner" @input="$emit('update:owner',$event.target.value)" />
                
            </div>
              <div class="mb-5">

                <label for="email" class="block text-gray-700 uppercase font-bold">Email</label>
                <input id="email" type="email" placeholder="Email del propietario" class="border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" :value="email" @input="$emit('update:email',$event.target.value)" />
                
            </div>

             <div class="mb-5">

                <label for="alta" class="block text-gray-700 uppercase font-bold">Alta</label>
                <input id="alta" type="date" placeholder="Email del propietario" class="border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md" :value="discharge" @input="$emit('update:discharge',$event.target.value)" />
                
            </div>

             <div class="mb-5">

                <label for="sintomas" class="block text-gray-700 uppercase font-bold">Síntomas</label>
                <textarea id="sintomas"  placeholder="Describe los síntomas" class="border-2 w-full p-2 mt-2 placeholder-gray-400 rounded-md h-40" :value="symptom" @input="$emit('update:symptom',$event.target.value)" />
                
            </div>
            <input type="submit" class="bg-indigo-600 w-full p-3 text-white uppercase font-bold hover:bg-indigo-700 cursor-pointer transition-colors" :value="[isEditing?'Guardar Cambio':'Registrar Paciente']" />
        </form>
    </div>
</template>

<style scoped>

</style>
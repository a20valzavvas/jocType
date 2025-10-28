<script setup>
    import { ref, computed, onMounted, onUnmounted } from 'vue';

    const filesDelTeclat = ref([
        ['Q', 'W', 'E', 'R', 'T', 'Y', 'U', 'I', 'O', 'P'],
        ['A', 'S', 'D', 'F', 'G', 'H', 'J', 'K', 'L'],
        ['Z', 'X', 'C', 'V', 'B', 'N', 'M']
    ]);

    const teclaPremuda = ref('');

    const estatDelJoc = ref({
        // Llista de paraules a escriure. Cada paraula és un objecte.
        paraules: [
            { id: 1, text: 'component', estat: 'pendent', errors: 0 },
            { id: 2, text: 'reactivitat', estat: 'pendent', errors: 0 },
            { id: 3, text: 'javascript', estat: 'pendent', errors: 0 },
            { id: 4, text: 'framework', estat: 'pendent', errors: 0 },
            { id: 5, text: 'template', estat: 'pendent', errors: 0 }
        ],
        // L'índex de la paraula que l'usuari ha d'escriure ara mateix.
        indexParaulaActiva: 0,

        // El text que l'usuari està introduint a l'input.
        textEntrat: '',

        // Un array on guardarem els resultats de cada paraula.
        estadistiques: [],
    });

    // Afegeix també una propietat computada per accedir fàcilment a la paraula activa
    const paraulaActiva = computed(() => {
        return estatDelJoc.value.paraules[estatDelJoc.value.indexParaulaActiva] || null; // Retorna null si no hi ha paraula activa
    });

    const lletresParaulaActiva = computed (() => {
        // Dividim la paraula activa en un array de lletres
        const paraula = paraulaActiva.value?.text || '';
        return paraula ? [...paraula] : [];
    });


    // Variable per guardar el temps d'inici de cada paraula
    let tempsIniciParaula = 0;

    // Funció per iniciar el cronòmetre
    function iniciarCronometreParaula() {
        tempsIniciParaula = Date.now();
    }

    const llargadaAnterior = ref(0); 
    
    // Funció principal que s'executa a cada pulsació
    function validarProgres() {
        // Iniciem el cronòmetre només quan es comença a escriure la primera lletra
        if (estatDelJoc.value.textEntrat.length === 1 && tempsIniciParaula === 0) {
            iniciarCronometreParaula();
        }

        const actual = estatDelJoc.value.textEntrat; 
        const longActual = actual.length;

        // Comprovem si s'ha afegit una nova lletra
        if (longActual > llargadaAnterior.value) {
            const activa = paraulaActiva.value; 
            const esPrefixValid = activa.text.startsWith(actual); 
            // Si el prefix no és vàlid, augmentem el comptador d'errors
            if (!esPrefixValid) {
                activa.errors++; 
                console.log(`Error a "${activa.text}" (total: ${activa.errors})`);
            }
        }

        llargadaAnterior.value = longActual;

        // Comprovem si la paraula escrita és igual a la paraula activa
        if (estatDelJoc.value.textEntrat === paraulaActiva.value.text) {
            const tempsTrigat = Date.now() - tempsIniciParaula;
        
            estatDelJoc.value.estadistiques.push({
            paraula: paraulaActiva.value.text,
            temps: tempsTrigat,
            errors: paraulaActiva.value.errors, 
            jocAcabat: false
            });

            paraulaActiva.value.estat = 'completada';

            // Següent paraula
            estatDelJoc.value.indexParaulaActiva++;
            

            // Si hi ha una següent paraula
            if (estatDelJoc.value.indexParaulaActiva < estatDelJoc.value.paraules.length) {
                // Netegem l'input i reiniciem el cronòmetre
                estatDelJoc.value.textEntrat = '';
                tempsIniciParaula = 0;
                llargadaAnterior.value = 0;
            } else {
            estatDelJoc.value.textEntrat = '';
            estatDelJoc.value.jocAcabat = true;
            }
        } 
    }

    // Funció per obtenir la classe CSS d'una lletra segons el seu estat
    function getClasseLletra(i){
        const lletraCorrecta = lletresParaulaActiva.value[i];
        const lletraEscrita = estatDelJoc.value.textEntrat[i];

        if (!lletraEscrita){
            return 'lletra-pendent';
        } else if (lletraEscrita === lletraCorrecta){
            return 'lletra-correcta';
        } else{
            return 'lletra-error';
        }
    }

    function handleKeyDown(event){
        const tecla = event.key.toUpperCase(); 
        teclaPremuda.value = tecla;

        setTimeout(() => {
            teclaPremuda.value = '';
        }, 100); 
    }

    onMounted(() => {
        window.addEventListener('keydown', handleKeyDown);
    });

    onUnmounted(() => {
        window.removeEventListener('keydown', handleKeyDown);
    });


</script>
<template>
    <div class="game-engine">
        <h1>Game Engine</h1>
        <div class="paraules-container">
        <!-- Iterem sobre la llista de paraules -->
            <div 
                v-for="(paraula, index) in estatDelJoc.paraules" 
                    :key="paraula.id"
                    class="paraula"
                    :class="{ 'paraula-activa': index === estatDelJoc.indexParaulaActiva }"
                >
                <template v-if="index === estatDelJoc.indexParaulaActiva">
                    <span
                        v-for="(lletra, i) in lletresParaulaActiva"
                        key="i"
                        :class="getClasseLletra(i)"
                    >
                        {{ lletra }}
                    </span>
                </template>
                <template v-else>
                    {{ paraula.text}}
                </template>
            </div>
        </div>
        <input 
            type="text" 
            class="text-input"
            v-model="estatDelJoc.textEntrat"
            @input="validarProgres"
            placeholder="Comença a escriure..."
        />
        <div class="teclat" v-for="(fila, filaIndex) in filesDelTeclat" :key="filaIndex">
            <button 
                v-for="(lletra, lletraIndex) in fila" 
                :key="lletraIndex"
                class="tecla"
                :class="{ activa: teclaPremuda === lletra}"
            >
                {{ lletra }}
            </button>

        </div>


        <div class="estadistiques" v-if="estatDelJoc.jocAcabat" >
            <h2>Estadístiques</h2>
            <ol>
                <li v-for="(estat, index) in estatDelJoc.estadistiques" :key="index">
                    <b>Paraula: </b> {{ estat.paraula }} <b>- Temps: </b> {{ (estat.temps / 1000).toFixed(2) }}s <b>- Errors: </b> {{ estat.errors }} <br><br>
                </li>
            </ol>
        </div>
  </div>
</template>
<style scoped>
    .game-engine{
        font-family: Arial, Helvetica, sans-serif;
    }

    .paraules-container{
        display: flex;
        gap: 10px;
        margin-bottom: 20px;
        text-align: center
    }
    .paraula-activa{
        background-color: gray;
        width: 10%;
        padding: 5px;
        border-radius: 10px;
        
    }

    .lletra-correcta{
        color: lightgreen;
        font-weight: bold;
    }

    .lletra-error{
        color: red;
    }

    .lletra-pendent{
        color: white;
    }

    .tecla {
        width: 40px;
        height: 40px;
        margin: 4px;
        font-size: 1.1em;
        border-radius: 6px;
        border: 1px solid #ccc;
        background-color: white;
        transition: background-color 0.2s, transform 0.1s;
    }

    .tecla.activa {
        background-color: lightgrey; 
        transform: scale(1.1);
    }
    
</style>
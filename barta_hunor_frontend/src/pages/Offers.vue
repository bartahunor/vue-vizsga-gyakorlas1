<script>
    import axios from 'axios';
    axios.defaults.baseURL = 'http://localhost:5000/api';

    export default{
        name: 'Offers',
        data() {
            return{
                ingatlanok: []
            }
        },
        mounted() {
            axios.get('/ingatlan')
                .then(response => {
                    this.ingatlanok = response.data;
                })
                .catch(error => {
                    console.log(error);
                })
        }
    }
</script>

<template>
    <h1 class="mb-4 text-center">Ajánlataink</h1>
    <table>
        <thead>
            <tr>
                <th>Kategória</th>
                <th>Leírás</th>
                <th>Hirdetés dátuma</th>
                <th>Tehermentes</th>
                <th>Fénykép</th>
            </tr>
        </thead>
        <tbody>
            <tr 
                v-for="ingatlan in ingatlanok"
                :key="ingatlan.id"
            >
                <td class="text-center">{{ ingatlan.kategoriaNev }}</td>
                <td>{{ ingatlan.leiras }}</td>
                <td class="text-center">{{ ingatlan.hirdetesDatuma }}</td>
                <td class="text-center" :class="ingatlan.tehermentes ? 'zold' : 'piros' ">{{ ingatlan.tehermentes ? 'igen' : 'nem'}}</td>
                <td><img :src="ingatlan.kepUrl" class="kep"></td>
            </tr>
        </tbody>
    </table>
</template>


<style scoped>
    table{
        width: 80%;
        border-collapse: collapse;
        margin: 20px auto;
        box-shadow: 5px 5px 15px 5px gray;

    }

    table th, table td {
        border-bottom: 1px solid gray;
        padding: 8px;
        text-align: left;
    }

    td {
        text-align: center;
    }

    .kep{
        height: 100px;
        margin: 0 auto;
        display: block;
    }

    .zold{
        color: green;
    }
    .piros{
        color: red;
    }
</style>
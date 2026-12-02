<script>
import axios from "axios"


export default ({
    name: 'Newad',
    data() {
        return {
            kategoriak: [],
            ujIngatlanUrlap: {
                kategoriaId: 0,
                hirdetesDatuma: new Date().toISOString().substr(0,10),
                leiras: '',
                tehermentes: false,
                kepUrl: ''
            },
            hibauzenet: '',
        }
    },
    mounted() {
        axios.get('/kategoriak')
            .then(response => {
                this.kategoriak = response.data
            })
            .catch(error => 
                console.log(error)
            )
    },
    methods: {
        mentes() {
            axios.post('/ujingatlan', this.ujIngatlanUrlap)
                .then(() => {
                    this.$router.push('/offers');
                })
                .catch(error => {
                    this.hibauzenet = error + " ";
                })
        }
    }

})
</script>


<template>
    <div class="container">
        <h2 class="mb-4 text-center">Új hirdetés elküldése</h2>
        <div class="row">
            <div class="offset-lg-3 offset-md-2 col-lg-6 col-md-8 col-12">
                <div class="mb-3">
                    <label for="category" class="form-label">Ingatlan kategóriája</label>
                    <select class="form-select" name="kategoriaId">
                        <option value="0">Kérem válasszon</option>
                        <option value="1">Ház</option>
                        <option value="2">Lakás</option>
                        <option value="3">Építési telek</option>
                        <option value="4">Garázs</option>
                        <option value="5">Mezőgazdasági terület</option>
                        <option value="6">Ipari ingatlan</option>
                    </select>
                </div>

                <div class="mb-3">
                    <label for="date" class="form-label">Hirdetés dátuma</label>
                    <input type="date" class="form-control" name="hirdetesDatuma">
                </div>
                <div class="mb-3">
                    <label for="description" class="form-label">Ingatlan leírása</label>
                    <textarea class="form-control" name="leiras" rows="3"></textarea>
                </div>
                <div class="form-check mb-3">
                    <input class="form-check-input" type="checkbox" name="tehermentes" checked>
                    <label class="form-check-label" for="creditFree">Tehermentes ingatlan</label>
                </div>
                <div class="mb-3">
                    <label for="pictureUrl" class="form-label">Fénykép az ingatlanról</label>
                    <input type="url" class="form-control" name="kepUrl">
                </div>
                <div class="mb-3 text-center">
                    <button class="btn btn-primary px-5">Küldés</button>
                </div>

                <div class="alert alert-danger alert-dismissible" role="alert">
                    <strong>Hiba szövege</strong>
                    <button type="button" class="btn-close"></button>
                </div>

            </div>
        </div>
    </div>
</template>
<template>
  <v-container>
    <v-number-input v-model="level" :min="1" :max="12"></v-number-input>
    <div>
      Clock is ticking... {{ seconds }}
    </div>
    <h2>Multiplications</h2>
    <v-row>
      <v-col cols="2" v-for="op in multiplications">
        <v-sheet class="op">
          <ul>
            <li v-for="n in op.numbers" style="text-align: right; list-style-type: none">
              {{ format(n) }}
            </li>
          </ul>
          <v-number-input
              control-variant="hidden"
              density="compact"
              :rules="[v => v == op.result]">
          </v-number-input>
        </v-sheet>
      </v-col>
    </v-row>

    <h2>Divisions</h2>
    <v-row>
      <v-col cols="2" v-for="op in divisions">
        <v-sheet class="op">
          <ul>
            <li v-for="n in op.numbers" style="text-align: right; list-style-type: none">
              {{ format(n) }}
            </li>
          </ul>
          <v-number-input
              control-variant="hidden"
              density="compact"
              :value="op.result"
              :rules="[v => v == op.result]">
          </v-number-input>
        </v-sheet>
      </v-col>
    </v-row>

    <h2>Additions</h2>
    <v-row>
      <v-col cols="2" v-for="op in additions">
        <v-sheet class="op">
          <ul>
            <li v-for="n in op.numbers" style="text-align: right; list-style-type: none">
              {{ format(n) }}
            </li>
          </ul>
          <v-number-input
              control-variant="hidden"
              density="compact"
              :rules="[v => v == op.result]">
          </v-number-input>
        </v-sheet>
      </v-col>
    </v-row>
  </v-container>
</template>

<script lang="ts">
import { ref } from 'vue';

export default {
  setup() {
    var seconds = ref(0);
    setInterval(() => {
      seconds.value += 1;
    }, 1000);
    return { seconds };
  },
  data() {
    return {
      time0: new Date(),
      level: 1,
      negatives: 15,
    };
  },
  computed: {
    additions() {
      var ops = [];
      var nb_ops = 6;
      for (var i = 0; i<nb_ops; i++) {
        var op = {
          result: 0,
          numbers: [],
        };
        for (var j = 0; j<10; j++) {
          var digits = this.level;
          var number = this.randsign(this.negatives) * this.randdigits(1, digits);
          op.numbers.push(number);
          op.result += number;
        }
        ops.push(op);
      }
      return ops;
    },
    multiplications() {
      var ops = [];
      var nb_ops = 6;
      for (var i = 0; i<nb_ops; i++) {
        var digitsA = Math.floor((this.level+3)/2);
        var digitsB = Math.floor((this.level+2)/2);
        var nbA = this.randdigits(1, digitsA);
        var nbB = this.randdigits(1, digitsB);
        var op = {
          numbers: [nbA, nbB],
          result: nbA * nbB,
        };
        ops.push(op);
      }
      return ops;
    },
    divisions() {
      var ops = [];
      var nb_ops = 6;
      for (var i = 0; i<nb_ops; i++) {
        var digitsA = Math.floor(this.level+1);
        var digitsB = Math.floor(0.6*this.level+0.6);
        var nbA = this.randdigits(1, digitsA);
        var nbB = this.randdigits(1, digitsB);
        var op = {
          numbers: [nbA, nbB],
          result: Math.floor(nbA / nbB),
        };
        ops.push(op);
      }
      return ops;
    }
  },
  methods: {
    format(n) {
      return new Intl.NumberFormat('fr-FR').format(n);
    },
    randint(min, max) {
      // random number in [min, max[
      return min + Math.floor((max - min) * Math.random());
    },
    randdigits(min, max) {
      // positive random number with number of digits in [min, max[
      return this.randint(10**(min-1), 10**max);
    },
    randsign(percent) {
      // -1 with percent probability else 1
      return (Math.random() < 0.01*percent) ? -1 : 1;
    }
  }
}
</script>

<style>

.op {
  padding: 4px;
  font-family: monospace, Georgia, serif;
}

</style>

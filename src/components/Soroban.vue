<template>
  <v-container>
    <v-container>
      <v-row align="center" justify="center">
        <v-col cols="3">
          <v-number-input id="level" density="compact" v-model="level" :min="1" :max="11" label="level"></v-number-input>
        </v-col>
        <v-col cols="3">
          <v-btn size="x-large" prepend-icon="mdi-timer" :readonly="true">{{ duration }}</v-btn>
        </v-col>
        <v-col cols="1">
          <v-btn icon="mdi-replay" @click="replay()" v-tooltip="'Regénérer la page'"></v-btn>
        </v-col>
        <v-col cols="1">
          <v-btn icon="mdi-theme-light-dark" @click="toggle_theme()" v-tooltip="'Thème clair/sombre'"></v-btn>
        </v-col>
      </v-row>
    </v-container>
    <v-form ref="form">
      <h2>Multiplications (3 minutes)</h2>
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
                :rules="[v => v == op.result]">&times;
            </v-number-input>
          </v-sheet>
        </v-col>
      </v-row>

      <h2>Divisions (3 minutes)</h2>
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
                :rules="[v => v == op.quotient]">Q
            </v-number-input>
            <v-number-input
                control-variant="hidden"
                density="compact"
                :rules="[v => v == op.remainder]">R
            </v-number-input>
          </v-sheet>
        </v-col>
      </v-row>

      <h2>Additions (6 minutes)</h2>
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
                :rules="[v => v == op.result]">&Sigma;
            </v-number-input>
          </v-sheet>
        </v-col>
      </v-row>
    </v-form>
  </v-container>
</template>

<script lang="ts">
import { useTheme } from 'vuetify';
import { ref } from 'vue';

export default {
  setup() {
    var seconds = ref(0);
    setInterval(() => {
      seconds.value += 1;
    }, 1000);
    var theme = useTheme();
    return { seconds, theme };
  },
  data() {
    return {
      level: 1,
      seed: 0,
    };
  },
  computed: {
    additions() {
      this.seed;  // recompute when the seed changes
      var ops = [];
      var nb_ops = 6;
      for (var i = 0; i<nb_ops; i++) {
        var terms : number[] = [];
        var sum = 0;
        for (var j = 0; j<10; j++) {
          var digits = this.level;
          var term = this.randdigits(1, digits);
          if (sum >= term && Math.random() < 0.3) {
            term *= -1;
          }
          terms.push(term);
          sum += term;
        }
        ops.push({ result: sum, numbers: terms });
      }
      return ops;
    },
    multiplications() {
      this.seed;  // recompute when the seed changes
      var ops = [];
      var nb_ops = 6;
      for (var i = 0; i<nb_ops; i++) {
        var digitsA = Math.floor((this.level+3)/2);
        var digitsB = Math.floor((this.level+2)/2);
        var nbA = this.randdigits(digitsA, digitsA);
        var nbB = this.randdigits(digitsB, digitsB);
        var op = {
          numbers: [nbA, nbB],
          result: nbA * nbB,
        };
        ops.push(op);
      }
      return ops;
    },
    divisions() {
      this.seed;  // recompute when the seed changes
      var ops = [];
      var nb_ops = 6;
      for (var i = 0; i<nb_ops; i++) {
        var digitsA = Math.floor(this.level+1);
        var digitsB = Math.floor(0.6*this.level+0.6);
        var nbA = Math.max(2, this.randdigits(1, digitsA));
        var nbB = Math.max(2, this.randdigits(1, digitsB));
        var op = {
          numbers: [nbA, nbB],
          quotient: Math.floor(nbA / nbB),
          remainder: nbA % nbB,
        };
        ops.push(op);
      }
      return ops;
    },
    duration() {
      var remain = this.seconds;
      var seconds = remain % 60;
      remain -= seconds;
      var minutes = (remain/60) % 60;
      remain -= 60*minutes;
      var hours = remain / 3600;
      return hours.toString().padStart(2, '0') + ":"
          + minutes.toString().padStart(2, '0') + ":"
          + seconds.toString().padStart(2, '0');
    }
  },
  methods: {
    format(n: number) {
      // pretty print the number
      return new Intl.NumberFormat('fr-FR').format(n);
    },
    randint(min: number, max: number) {
      // random number in [min, max[
      return min + Math.floor((max - min) * Math.random());
    },
    randdigits(min: number, max: number) {
      // positive random number with number of digits in [min, max[
      var res = this.randint(10**(min-1), 10**max);
      if (res%10 == 0) {
        res += this.randint(1, 10);
      }
      return res;
    },
    replay() {
      this.seconds = 0;
      this.seed += 1;
      this.$refs.form.reset();
    },
    toggle_theme() {
      this.theme.toggle();
    }
  },
  watch: {
    level() {
      this.replay()
    }
  }
}
</script>

<style>

.op {
  padding: 4px;
  font-family: monospace;
}

.op li {
  padding-right: 16px;
}

.v-form input {
  text-align: right;
}

#level {
  height: 50px;
}

#level-messages {
  display: none;
}

</style>

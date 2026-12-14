<template>
  <v-container>
    <v-number-input v-model="level" :min="1" :max="12" label="level"></v-number-input>
    <v-container>
      <v-row align="center" justify="center">
        <v-col cols="auto">
          <v-btn size="x-large" prepend-icon="mdi-timer" :readonly="1">{{ duration }}</v-btn>
        </v-col>
        <v-col cols="auto">
          <v-btn icon="mdi-replay" @click="replay()"></v-btn>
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
      level: 1,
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
          var number = this.randdigits(1, digits);
          if (op.result >= number && Math.random() < 0.3) {
            number *= -1;
          }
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
      return `${this.zpad(hours)}:${this.zpad(minutes)}:${this.zpad(seconds)}`;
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
      var res = this.randint(10**(min-1), 10**max);
      if (res%10 == 0) {
        res += this.randint(1, 10);
      }
      return res;
    },
    replay() {
      this.seconds = 0;
      this.$refs.form.reset();
    },
    zpad(i) {
      if (i<10) {
        return '0' + String(i);
      } else {
        return String(i);
      }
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

</style>

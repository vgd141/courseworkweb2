<template>
  <div>
    <h2>Score: {{ score }} out of {{ words.length }}</h2>
    <h3>Question: {{ question }} / {{ words.length }}</h3>

    <form action="#" @submit.prevent="onSubmit">
      <div class="ui labeled input fluid">
        <div class="ui label">
          <i class="germany flag"></i> German
        </div>
        <input type="text" readonly :disabled="testOver" :value="currWord.german"/>
      </div>
      <div class="ui labeled input fluid">
        <div class="ui label">
          <i class="united kingdom flag"></i> English
        </div>
        <input type="text" placeholder="Enter word..." v-model="english" :disabled="testOver" autocomplete="off" />
      </div>

      <div class="ui labeled input fluid">
        <div class="ui label">
          <i class="france flag"></i> French
        </div>
        <input type="text" placeholder="Enter word..." v-model="french" :disabled="testOver" autocomplete="off" />
      </div>

      

      <button class="positive ui button" :disabled="testOver">Submit</button>
    </form>

    <p :class="['results', resultClass]">
      <span v-html="result"></span>
    </p>
  </div>
</template>

<script>
export default {
  name: 'vocab-test',
  props: {
    words: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      randWords: [...this.words].sort(() => 0.5 - Math.random()),
      incorrectGuesses: [],
      correctGuesses: [],
      partialCorrect: [],
      result: '',
      resultClass: '',
      english: '',
      french: '',
      score: 0,
      question: 0,
      testOver: false
    };
  },
  computed: {
    currWord: function() {
      return this.randWords.length ? this.randWords[0] : '';
    }
  },
  methods: {
    onSubmit: function() {
      
      
      const validEnglish = this.currWord.english.trim().toLowerCase();
      const validFrench = this.currWord.french.trim().toLowerCase();
      

      const inputEnglish = this.english.trim().toLowerCase();
      const inputFrench = this.french.trim().toLowerCase();

      const englishCorrect = inputEnglish === validEnglish;
      const frenchCorrect = inputFrench === validFrench;

      //Correct case
      if (englishCorrect && frenchCorrect) {
        this.score += 1;
        this.result = 'Correct!';
        this.resultClass = 'success';
        this.correctGuesses.push(this.currWord.german);
        this.question += 1;
      }
      //Parially correct case
      else if (englishCorrect || frenchCorrect ) {
        this.score += 0.5;
        this.result = 'Partially Correct!';
        this.resultClass = 'success';
        this.partialCorrect.push(this.currWord.german);
        this.question += 1;
      } else {
        this.result = 'Wrong!';
        this.resultClass = 'error';
        this.incorrectGuesses.push(this.currWord.german);
        this.question += 1;
      }

      this.english = '';
      this.french = '';
      this.randWords.shift();

      if (this.randWords.length === 0) {
        this.testOver = true;
        this.displayResults();
      }
    },
    displayResults: function() {
      const incorrect = this.incorrectGuesses.join(', ');
      const partially = this.partialCorrect.join(', ');

      this.result = '';

      if (this.incorrectGuesses.length === 0 && this.partialCorrect.length === 0) {
        this.result = 'You got all words correct! Well done!';
        this.resultClass = 'success';
      } else {
        if (this.partialCorrect.length > 0) {
          this.result = `<strong>You got the following words partially correct:${partially}<br>`;
        }
        if (this.incorrectGuesses.length > 0) {
            this.result += `<strong>You got the following words wrong: ${incorrect}`;
        }
        this.resultClass = 'error';
      }
    }
  }
};
</script>

<style scoped>
.results {
  margin: 25px auto;
  padding: 15px;
  border-radius: 5px;
}

.error {
  border: 1px solid #ebccd1;
  color: #a94442;
  background-color: #f2dede;
}

.success {
  border: 1px solid #d6e9c6;
  color: #00ff04;
  background-color: #dff0d8;
}
</style>
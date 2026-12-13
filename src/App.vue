<script setup>
import { reactive, computed } from 'vue';

const estado = reactive({
  numeroA: 536,
  numeroB: 7,
  operacao: 'adicao',
});

const rotuloOperacao = computed(() => {
  switch (estado.operacao) {
    case 'adicao':
      return 'Adição (+)';
    case 'subtracao':
      return 'Subtração (−)';
    case 'multiplicacao':
      return 'Multiplicação (×)';
    case 'divisao':
      return 'Divisão (÷)';
    default:
      return '';
  }
});

const resultado = computed(() => {
  const a = Number(estado.numeroA);
  const b = Number(estado.numeroB);

  if (Number.isNaN(a) || Number.isNaN(b)) {
    return 'Números inválidos';
  }

  switch (estado.operacao) {
    case 'adicao':
      return a + b;
    case 'subtracao':
      return a - b;
    case 'multiplicacao':
      return a * b;
    case 'divisao':
      if (b === 0) {
        return 'Divisão por zero indisponível';
      }
      return a / b;
    default:
      return 0;
  }
});

const resultadoFormatado = computed(() => {
  if (typeof resultado.value === 'string') {
    return resultado.value;
  }
  return Number.isInteger(resultado.value)
    ? String(resultado.value)
    : resultado.value.toLocaleString('pt-BR', { maximumFractionDigits: 6 });
});
</script>

<template>
  <div class="cena">
    <div class="brilho-topo"></div>

    <main class="painel-glass" aria-label="Calculadora aritmética">
      <header class="cabecalho">
        <span class="badge">VUE 3 • TEMPO REAL</span>
        <h1 class="titulo">Calculadora Aritmética</h1>
        <p class="subtitulo">
          Altere os números ou a operação para atualizar o resultado instantaneamente.
        </p>
      </header>

      <section class="grade-campos">
        <div class="campo">
          <label for="numero-a">Primeiro número</label>
          <input
            id="numero-a"
            v-model.number="estado.numeroA"
            type="number"
            step="any"
            placeholder="0"
          />
        </div>

        <div class="campo">
          <label for="numero-b">Segundo número</label>
          <input
            id="numero-b"
            v-model.number="estado.numeroB"
            type="number"
            step="any"
            placeholder="0"
          />
        </div>

        <div class="campo campo--cheio">
          <label for="operacao">Operação aritmética</label>
          <div class="select-wrap">
            <select id="operacao" v-model="estado.operacao">
              <option value="adicao">Adição (+)</option>
              <option value="subtracao">Subtração (-)</option>
              <option value="multiplicacao">Multiplicação (×)</option>
              <option value="divisao">Divisão (÷)</option>
            </select>
          </div>
        </div>
      </section>

      <section class="visor-glass" aria-live="polite">
        <div class="visor-topo">
          <span>Resultado</span>
          <span class="operacao-ativa">{{ rotuloOperacao }}</span>
        </div>
        <div class="valor-resultado">{{ resultadoFormatado }}</div>
      </section>
    </main>
  </div>
</template>

<style>
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html,
body,
#app {
  display: block;
  width: 100%;
  max-width: none;
  min-height: 100vh;
  margin: 0;
  padding: 0;
  overflow-x: hidden;
  font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  color: #ffffff;
}
</style>

<style scoped>
.cena {
  position: relative;
  width: 100%;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 36px 24px;
  background-image: linear-gradient(
      145deg,
      rgba(13, 10, 28, 0.28),
      rgba(22, 12, 46, 0.42)
    ),
    url('/bg.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
  overflow: hidden;
}

.brilho-topo {
  position: absolute;
  width: 540px;
  height: 540px;
  top: -160px;
  right: -140px;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(255, 138, 128, 0.3) 0%,
    rgba(168, 85, 247, 0.16) 45%,
    transparent 72%
  );
  pointer-events: none;
  filter: blur(18px);
}

.painel-glass {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 820px;
  padding: 40px 36px;
  border-radius: 28px;
  background: rgba(255, 255, 255, 0.12);
  backdrop-filter: blur(22px) saturate(150%);
  -webkit-backdrop-filter: blur(22px) saturate(150%);
  border: 1px solid rgba(255, 255, 255, 0.25);
  box-shadow:
    0 24px 60px rgba(10, 6, 26, 0.45),
    inset 0 1px 0 rgba(255, 255, 255, 0.35);
}

.cabecalho {
  margin-bottom: 28px;
}

.badge {
  display: inline-block;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: #ffe2dc;
  background: rgba(255, 255, 255, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.22);
  padding: 6px 12px;
  border-radius: 999px;
  margin-bottom: 14px;
}

.titulo {
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(1.9rem, 4vw, 2.5rem);
  font-weight: 700;
  letter-spacing: -0.025em;
  line-height: 1.15;
  margin-bottom: 8px;
  text-shadow: 0 2px 18px rgba(0, 0, 0, 0.25);
}

.subtitulo {
  font-size: 0.98rem;
  line-height: 1.5;
  color: rgba(255, 255, 255, 0.85);
}

.grade-campos {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
  margin-bottom: 24px;
}

.campo {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.campo--cheio {
  grid-column: 1 / -1;
}

label {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 0.82rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.9);
}

input[type='number'],
select {
  width: 100%;
  padding: 14px 16px;
  border-radius: 14px;
  border: 1px solid rgba(255, 255, 255, 0.22);
  background: rgba(16, 10, 34, 0.36);
  color: #ffffff;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 1.05rem;
  font-weight: 500;
  outline: none;
  transition: border-color 0.2s ease, background-color 0.2s ease, box-shadow 0.2s ease;
}

input[type='number']:hover,
select:hover {
  border-color: rgba(255, 255, 255, 0.38);
  background: rgba(20, 12, 42, 0.46);
}

input[type='number']:focus,
select:focus {
  border-color: rgba(255, 196, 184, 0.85);
  background: rgba(22, 13, 46, 0.58);
  box-shadow: 0 0 0 3px rgba(255, 155, 140, 0.22);
}

.select-wrap {
  position: relative;
}

select {
  appearance: none;
  -webkit-appearance: none;
  cursor: pointer;
  padding-right: 42px;
  background-image: linear-gradient(45deg, transparent 50%, rgba(255, 255, 255, 0.85) 50%),
    linear-gradient(135deg, rgba(255, 255, 255, 0.85) 50%, transparent 50%);
  background-position: calc(100% - 18px) calc(50% - 2px), calc(100% - 13px) calc(50% - 2px);
  background-size: 5px 5px, 5px 5px;
  background-repeat: no-repeat;
}

select option {
  background-color: #1c1036;
  color: #ffffff;
}

.visor-glass {
  padding: 24px 26px;
  border-radius: 20px;
  background: rgba(12, 7, 28, 0.38);
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18);
}

.visor-topo {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 10px;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.74);
}

.operacao-ativa {
  color: #ffd6ce;
  font-family: 'Space Grotesk', sans-serif;
}

.valor-resultado {
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(2rem, 5vw, 2.8rem);
  font-weight: 700;
  letter-spacing: -0.02em;
  word-break: break-word;
  color: #ffffff;
}

@media (max-width: 640px) {
  .cena {
    padding: 20px 14px;
  }

  .painel-glass {
    padding: 26px 20px;
    border-radius: 22px;
  }

  .grade-campos {
    grid-template-columns: 1fr;
  }
}
</style>
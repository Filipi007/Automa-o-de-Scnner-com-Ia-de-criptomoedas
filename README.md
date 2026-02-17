🚀 Automação de Scanner com IA de Criptomoedas

Algoritmo de monitoramento em tempo real para o mercado de Futuros da Binance, utilizando a biblioteca CCXT e o modelo Google Gemini 2.0 Flash para detecção automatizada de fluxo institucional e anomalias de volume em centenas de ativos simultaneamente.

---

## 🛠️ Stack Tecnológica
* **Linguagem:** Python 3.10+
* **Inteligência Artificial:** Google Gemini 2.0 Flash API (Orquestração de Sinais)
* **Interface Financeira:** CCXT (Conexão via API Binance Futures)
* **Notificação:** Telegram Bot API

---

## 🌟 Funcionalidades Principais
* **Scanner Global:** Monitoramento simultâneo de todos os pares USDT-M Perpétuos.
* **Análise de Volume Relativo:** Identificação de picos de volume atípicos (Smart Money Flow).
* **Integração com LLM:** Processamento e formatação de alertas estratégicos via IA.
* **Caminhos Rápidos:** Geração automática de links diretos para operação e cadastro de afiliados.

---

## 📊 Demonstração do Sistema

### 🖥️ Varredura Global em Tempo Real
Aqui o scanner processa centenas de moedas simultaneamente em busca de anomalias:
> **[ADICIONE SEU PRINT ![photo_4945046592830508064_w](https://github.com/user-attachments/assets/da544110-6ce0-46ce-aa9a-d62fa6175b4d)
DO TERMINAL AQUI]**

### 📱 Entrega de Sinais via Telegram
Alertas formatados com gestão de risco e links inteligentes:
> **[ADICIONE SEU PRINT DO TE![photo_4945046592830508063_y](https://github.com/user-attachments/assets/b52e68a5-5625-4f4e-b80d-fa7bd9c7a744)
LEGRAM AQUI]**

Abaixo está uma versão simplificada da estrutura do scanner. Esta versão demonstra a conexão com a API da Binance e a lógica de orquestração de mensagens, sem expor as chaves privadas ou a fórmula proprietária de análise de fluxo.

```python
import ccxt
import time

# Configurações de Mercado
exchange = ccxt.binance({
    'options': {'defaultType': 'future'},
    'enableRateLimit': True
})

def scanner_global():
    print("🔎 Iniciando varredura global de ativos...")
    exchange.load_markets()
    
    # Filtra todos os pares USDT Perpétuos ativos
    symbols = [s for s in exchange.symbols if '/USDT' in s]
    
    for symbol in symbols:
        try:
            # Lógica de processamento de volume e IA aqui
            print(f"Analisando fluxo em: {symbol}")
            time.sleep(0.1) # Proteção contra Rate Limit
        except Exception as e:
            continue

if __name__ == "__main__":
    scanner_global()

---

## 🛡️ Disclaimer e Uso
Este projeto foi desenvolvido para fins de portfólio e estudo de integração de IA com mercados financeiros. O código disponibilizado nesta versão pública é um template simplificado (Boilerplate). A lógica proprietária de análise de fluxo e as chaves de acesso não estão incluídas.

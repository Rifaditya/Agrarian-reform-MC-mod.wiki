# 💻 Comandos Brigadier e administração

O **Agrarian Reform** integra-se perfeitamente ao sistema de comandos Brigadier e às `/gamerule` nativas.

---

## 📊 Infobox de comandos

| Property | Value |
| :--- | :--- |
| **Mecanismo de comandos** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **Nível de permissão** | Nível 2 (Exige OP / Administrador para alterações) |
| **Autocompletar com Tab** | Autocompletar dinâmico para todas as regras |

---

## 🛠️ Exemplos de uso e administração

### 1. Controles de solo e proteção
```bash
# Ativar imunidade total contra pisoteamento para jogo tranquilo
/gamerule agrarian_reform:total_trample_immunity true

# Reativar mecânicas realistas de pisoteamento (exige Passo suave)
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. Ajustes de irrigação e clima
```bash
# Expandir o raio de irrigação de fontes de água para 10 blocos
/gamerule agrarian_reform:hydration_source_range 10

# Aumentar aceleração da chuva para 2 estágios extras por tick
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. Calibração da velocidade global de crescimento
```bash
# Acelerar o crescimento de todas as plantas para velocidade dobrada (200%)
/gamerule agrarian_reform:global_growth_multiplier 200

# Pausar o crescimento de todas as plantações no mundo (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[Regras de jogo (GameRules)|pt_br-GameRules]] and [[Configuração em dois níveis|pt_br-Configuration]]*.

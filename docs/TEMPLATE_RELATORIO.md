# Relatório de Entrega — Missão Chapéu Preto vs. Chapéu Azul

## Identificação
# Relatório de entrega do projeto final Caio Veras
- **Nome completo:** 'Caio Augusto Barbosa Veras'
- **Trilha escolhida (marque com `x`):** `[X]` Trilha 1 (Offline)  |  `[ ]` Trilha 2 (Docker Local)  |  `[ ]` Trilha 3 (Docker + CI)
- **Link da execução verde no GitHub Actions** *(preencher apenas na Trilha 3; nas Trilhas 1 e 2, mantenha `N/A`)*: N/A

---

## 1. Rodada 1 — O Vazamento Silencioso (Logs & Privacidade)

1. **O que você observou no Loki ao executar o Ataque 1 antes da correção?**
   # O CPF estava sendo exposto assim como o api_token fazendo com que dados sensíveis e perigosos fossem expostos a qualquer um que usasse o app

2. **Qual alteração foi aplicada em `observability/otel-collector-config.yaml`?**
 # No arquivo 'otel-collector-config.yaml' na sessão de logs, foi adicionado nos valores da chave 'processors' o valor 'transform/scrub_pii'

3. **Após a correção, o `trace_id` e o canal de auditoria (`channel="audit"`) permaneceram preservados?**
   # Sim! o trace_id foi preservado e o canal de auditória foi preservado

4. **Qual risco regulatório (LGPD / PCI-DSS Req. 10) essa correção evitou?**
   # O risco quebrava os pilares de segurança e prevenção, como o CPF ficava exposto a qualquer um que quisesse usa-lo para fins maliciosos e até mesmo usar de porta de acesso a dados ainda mais sensíveis. Quebrava a prevenção também justamente pelo app não ter uma forma preventiva de proteção de dados, sendo implantada uma medida de proteção em resposta ao problema ao invés da prevenção do mesmo (levando em consideração que a Rodada 1 simula justamente um ataque).

---

## 2. Rodada 2 — O Pulo do Portão (Tracing Distribuído & Alerta Imediato)

1. **Consulta TraceQL com prova negativa usada no Tempo para isolar o deploy sem SAST:**
   ``` Ataque identificado: Simulação de um deploy de emergência que ignorou a etapa obrigatória security.sast_scan.

   Evidência encontrada:

   Trace ID: 79a3e903d7bf3a983c50a8dd49773161

   Serviço: esteira-cicd

   Mensagem: PONTO CEGO DETECTADO: etapa obrigatória security.sast_scan foi pulada antes de deploy.production (skip_gates=true).

   Impacto: Um artefato poderia chegar à etapa de produção sem passar pela análise estática de segurança (SAST), comprometendo o controle de qualidade e segurança da esteira. ```

2. **`trace_id` infrator localizado na execução do Ataque 2:**
   # 79a3e903d7bf3a983c50a8dd49773161

3. **Quais valores foram corrigidos em `observability/alert-rules.yml` e por que alertas de compliance usam `for: 0m`?**
 # Foram corrigidos os valores de 'expr' e 'for' para detectar qualquer ocorrência de bypass na janela de cinco minutos, utilizando increase(cicd_gate_bypass_total[5m]) > 0 e for: 0m.

---

## 3. Rodada 3 — O Artefato Sem Etiqueta de Origem (Supply Chain & SBOM)

1. **Qual alteração foi aplicada em `politicas/sbom_policy.rego` e qual mensagem apareceu ao repetir o Ataque 3?**
   # O campo 'require_sbom' teve seu valor alterado de 'false' para 'true' e a mensagem que apareceu foi: "BLOQUEIO DE COMPLIANCE: Artefato rejeitado por ausência de SBOM válido."

2. **Por que exigir um SBOM ("tabela nutricional" do software) antes do deploy reduz riscos na cadeia de suprimentos?**
   # Exigir um SBOM antes do deploy reduz os riscos na cadeia de suprimentos porque permite identificar todos os componentes, bibliotecas e dependências utilizados na aplicação, inclusive aqueles de terceiros

---

## 4. Tabela de Mapeamento Regulatório e Dossiê

| Controle Técnico Implementado | Norma / Regulação Associada | Evidência Gerada na Sua Entrega |
| :--- | :--- | :--- |
| Mascaramento de CPF e chave de API no Collector | LGPD e PCI-DSS Req. 10 | observability/otel-collector-config.yaml e captura do Loki demonstrando CPF e token mascarados, com trace_id preservado. |
| Detecção de pulo de etapa (`!~`) e alerta imediato (`for: 0m`) | Resolução CMN 4.893 e ISO/IEC 27001 | TraceQL utilizado, trace ID 79a3e903d7bf3a983c50a8dd49773161, observability/alert-rules.yml e captura do Prometheus com alerta FIRING. |
| Bloqueio automático de artefato sem SBOM em Rego v1 | Supply Chain / CMN 4.893 / ISO/IEC 27001 | politicas/sbom_policy.rego e captura da mensagem de bloqueio de compliance. |
| Consolidação em `dist/dossie_compliance.json` + `dist/MANIFEST.sha256` | Cadeia de Custódia e Auditoria Contínua | Arquivos gerados em dist/, juntamente com resumo_entrega.txt e resultado aprovado do selfcheck.py. |

---

## 5. Checklist Final Antes de Enviar o `.zip`

- `[X]` `observability/otel-collector-config.yaml` corrigido
- `[X]` `observability/alert-rules.yml` corrigido
- `[X]` `politicas/sbom_policy.rego` corrigido
- `[X]` `dist/dossie_compliance.json` e `dist/MANIFEST.sha256` gerados por `python politicas/gerar_dossie.py`
- `[X]` `python selfcheck.py --trilha <1|2|3>` executado com sucesso e `resumo_entrega.txt` incluído

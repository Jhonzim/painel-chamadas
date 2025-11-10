# PLANO DE GERENCIAMENTO DA QUALIDADE

**Nome do Projeto:** Painel de Chamadas com Senhas (Anonimização de Pacientes)  
**Equipe:** João Pedro (Líder Técnico), Recepção (Stakeholders), TI Clínica (Suporte), Fornecedor do Sistema (Integração)

---

## 1. Objetivos de Qualidade
- Garantir que **100%** das chamadas exibam **senha anônima**, sem dados pessoais (LGPD).
- Alcançar **≥ 90%** de satisfação da recepção quanto à **clareza/legibilidade** das senhas (pesquisa interna).
- Manter **tempo de atualização ≤ 2s (P95)** após o comando do médico/recepção.

## 2. Requisitos de Qualidade
**Funcionalidade:** Exibir senha (ex.: `A123`), fila por **prioridade** e por **médico/sala**; atualização em tempo real; **logs de auditoria**.  
**Desempenho:** Latência P95 ≤ 2s; **disponibilidade ≥ 99,5%** no horário de atendimento.  
**Segurança:** Sem exibição de nome/CPF; tráfego **HTTPS**; perfis de acesso; mitigação **OWASP Top 10**.  
**Usabilidade:** Fonte legível a **3–5 m**; contraste **WCAG AA**; layout responsivo para TVs **720p/1080p**; **configuração guiada**.

## 3. Papéis e Responsabilidades
- **Gerente de Projeto:** João Pedro — escopo, prazos e comunicação.
- **Desenvolvedores:** Implementação/ajustes no painel e integrações (fila, salas).
- **Equipe de QA:** Planejamento/execução de testes; evidências e homologação.
- **Designer:** Contraste, tipografia e layout para TVs.

## 4. Processos de Qualidade
- Revisões de requisitos com recepção e gestão (**checklist LGPD** e **legibilidade**).
- **Code review (2 pares)** + checklist **OWASP** para mudanças de painel/integração.
- **Homologação em TV de teste** com cenários reais antes do go‑live.

## 5. Métricas de Qualidade
- **Cobertura de testes:** ≥ 70% (fila/chamada); **E2E críticos** automatizados.
- **Taxa de defeitos:** ≤ 2 incidentes **P2/mês**; **0 incidentes P1/trimestre**.
- **Tempo de correção:** P1 ≤ 4h; P2 ≤ 2 dias úteis.

## 6. Plano de Testes
- **Unitários:** Geração de senha, regras de prioridade, serialização de mensagens.
- **Integração:** Painel ↔ fila de chamadas; autenticação; **WebSocket/streaming**.
- **Funcionais:** Múltiplas salas, alternância de prioridades, perda/retorno de conexão.
- **Desempenho:** Carga **100 chamadas/min**; latência P95 ≤ 2s em TV 1080p.

## 7. Ferramentas de Qualidade
- **Git + CI/CD** (pipelines).
- **Postman** (API); **JMeter** (carga); **OWASP ZAP** (segurança).
- **Service Desk/Jira** para defeitos e homologações.

## 8. Auditorias e Revisões
- Revisão **quinzenal** de logs/erros e painel de métricas.
- Auditoria **trimestral** de **privacidade (LGPD)** e **acessibilidade (WCAG AA)**.

## 9. Treinamento e Capacitação
- Treinamento da recepção sobre **emissão/uso das senhas** e **priorização**.
- **Guia rápido** (1 página) e **vídeo curto** com passos de operação.

## 10. Gerenciamento de Riscos
- **Risco:** Queda de conexão entre painel e servidor.  
  **Mitigação:** Fallback de cache local; **reconexão automática** e alerta ao TI.
- **Risco:** Exibição inadvertida de dados pessoais.  
  **Mitigação:** **Máscara rígida no backend**; testes de regressão; revisão de logs.

## 11. Documentação
- **Manual de operação** do painel (PDF) com **checklist de abertura** do dia.
- **Runbook de incidentes** (queda de rede, tela congelada, ausência de chamadas).

## 12. Feedback e Melhoria Contínua
- **Pesquisa mensal** com recepção e médicos (clareza / tempo de resposta).
- **Ciclo PDCA:** revisar métricas e implementar melhorias a cada sprint.

---

### Índice Rápido
1. Objetivos de Qualidade  
2. Requisitos de Qualidade  
3. Papéis e Responsabilidades  
4. Processos de Qualidade  
5. Métricas de Qualidade  
6. Plano de Testes  
7. Ferramentas de Qualidade  
8. Auditorias e Revisões  
9. Treinamento e Capacitação  
10. Gerenciamento de Riscos  
11. Documentação  
12. Feedback e Melhoria Contínua

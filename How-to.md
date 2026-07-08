# Manual de Uso Rápido: TraceChat Multiplataforma
**Desenvolvimento:** Mariel Stedile Torres

## Guia de Uso para Chats montados no IPED

### Parte 1: Preparação no Computador
1. No seu computador, crie uma pasta para cada conversa que deseja processar.

### Parte 2: Preparação no IPED (Siga a ordem exata para garantir o funcionamento):
2. Limpe os filtros e desmarque todos os itens.
3. Na categoria **Chats**: Selecione o chat de interesse > **Opções** > **Marcação Avançada** > **Marcar itens destacados e subitens** (`Ctrl+R`).
4. Selecione: **Opções** > **Exportar Propriedades dos Itens Marcados**.
5. Na janela **Escolher Propriedades** (IPED V4.3.1) selecione para que sejam exibidas **TODAS** as colunas > Marque todos os itens usando a caixa de seleção **Marcar/Desmarcar tudo**.
6. Salve com o nome de seu interesse, no formato `CSV`, na pasta do caso.
7. Limpe os itens marcados (caixa de seleção no canto superior direito).
8. Ainda na categoria **Chats**: Selecione o chat > **Opções** > **Marcação Avançada** > **Marcar itens destacados e referências** (`Ctrl+F`).
9. Selecione: **Opções** > **Exportar Propriedades dos Itens Marcados**.
10. Na janela **Escolher Propriedades** (IPED V4.3.1) selecione para que sejam exibidas **TODAS** as colunas > Marque todos os itens usando a caixa de seleção **Marcar/Desmarcar tudo**.
11. Salve com o nome de seu interesse, no formato `CSV`, na pasta do caso.
12. Selecione: **Opções** > **Exportar Itens Marcados** > Salve na pasta do caso.

> [!NOTE]
> **Nota 1:** Repita para cada chat, salvando em uma nova pasta cada conversa.

> [!NOTE]
> **Nota 2:** Para o processamento do **SKYECC**, Executar apenas até o passo 11, salvando os arquivos gerado na mesma pasta onde estão os arquivos 'conversation'.

### Parte 3: No TraceChat
* **Seleção:** Clique em 'Selecionar' e aponte para a pasta criada.
* **Configuração:** No menu 'Configurações de Saída', escolha o Fuso Horário desejado.
* **Execução:** Clique no botão verde 'PROCESSAR'.
* **Nota:** O sistema varrerá a pasta. Se houver conflitos, um alerta vermelho aparecerá.
* **Filtro:** Na janela que abrir, confira o período encontrado e ajuste a Data Inicial e Final.
* **Conclusão:** Aguarde a barra de progresso. Ao final, uma janela mostrará os links para o Relatório e o Log.

## Solução de Conflitos

> [!WARNING]
> **Erro 'Conflito de Fontes':** Existem arquivos de WhatsApp e SkyECC na mesma pasta. Separe-os em pastas distintas.

> [!WARNING]
> **Erro 'Arquivos Duplicados':** Existem dois CSVs com o mesmo cabeçalho. Mantenha apenas o correto.

## Funcionalidades Principais
* **Autodetecção Inteligente:** Localiza e classifica arquivos automaticamente.
* **Modo Estrito:** Bloqueia execução se houver ambiguidade de arquivos.
* **Fuso Horário Dinâmico:** Converte UTC para o horário local selecionado.
* **Mídia Visual:** Gera thumbnails para vídeos, PDFs e imagens.
* **Auditoria Completa:** Gera Log (.txt) com rastreabilidade total.
* **Saída Organizada:** Cria pasta exclusiva `[RESULTADOS]` para não misturar arquivos.
> [!WARNING]
>    <mark>A responsabilidade pela veracidade e conferência dos dados é do usuário. Sempre cheque se os dados estão corretos!</mark>

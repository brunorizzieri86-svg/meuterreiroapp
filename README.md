# MEU TERREIRO — V0.9.3.0

Pacote de publicação para GitHub Pages.

## Publicação

Extraia o ZIP e envie o conteúdo para a raiz do repositório: index.html, manifest.json, sw.js, manual.html, assets/ e icons/. Preserve os nomes e as pastas. O aplicativo pode ser instalado quando servido por HTTPS. Para atualizar uma versão existente, faça backup no aplicativo antes de substituir os arquivos.

## Trabalhos Espirituais

- Desktop: menu lateral, abaixo de Festas & Eventos.
- Celular: botão Trabalhos na barra inferior. Estoque & Compras fica em Mais.
- Catálogo editável: mão e chão, bicho/item adicional e materiais.
- Orçamento para pessoa cadastrada ou destinatário avulso.
- Itens personalizados, quantidades, desconto, validade e vencimento.
- PDF com assinatura do aplicativo e WhatsApp com prévia.
- Anotação interna e checklist separados do conteúdo compartilhado.
- Agenda e cobrança financeira com confirmação e proteção contra duplicidade.

Cobranças geradas por "Gerar cobrança" começam Pendentes; o botão "Receber" lança o valor como Recebido no Financeiro. Alterar o catálogo não muda valores de orçamentos já salvos. Os nomes e serviços são definidos pelo responsável da casa.

## V0.6.2.0 · Terreiro Conectado, guia e painel de acessos
- Plano online renomeado para **Terreiro Conectado**.
- Botões "Quero assinar" abrem o WhatsApp (11) 95352-5141 com mensagens distintas: uma para o plano PRO (com ID do aparelho) e outra para o Terreiro Conectado; ambas dizem que vêm do app MEU TERREIRO.
- Nova tela **Como funciona o MEU TERREIRO** (seletor, login e cadastro).
- Convite de filhos/cambonos por um único link: a pessoa escolhe Filho(a) ou Cambono, cria a própria senha e aguarda aprovação.
- **Acessos & Nuvem** em abas: Convidar, Pessoas (Aprovar, Recusar, Desativar, Reativar, Remover, com filtros), Pagamentos, Avisos e orientações, Plano e sincronização.

## V0.6.0.3 · Telas de entrada mais claras
Seletor de módulos explica as duas formas de uso (somente neste aparelho, offline, ou **Terreiro Conectado**, online) e avisa que filhos, cambonos e consulentes dependem do convite do Pai/Mãe. Login do Pai/Mãe separa a Casa Conectada do modo offline (30 dias grátis). Cadastro explica o que é o cadastro e o código de liberação e oferece o modo offline sem código. Recuperação de senha informa que o link vai por e-mail. O nome do plano online fica na constante `MT_PLANO` e o WhatsApp para pedir código em `MT_CONTATO` (dentro do script `mt-cloud-js`). Novo `supabase/04_painel_dev.sql` (gerador privado de códigos, entregue à parte).

## V0.6.0.2 · Quatro módulos integrados

Novo na V0.6.0.2: **código de liberação** (uso único, gerado por você) para criar uma casa e **plano online por casa** com vencimento, aviso, suspensão e renovação por código. Rode também `supabase/03_liberacao.sql` (veja o passo 4-B do guia).

Correção V0.6.0.2: botão de mostrar senha funcionando; cadastro mostra qual campo está errado e como preencher; falha ao gravar no aparelho agora aparece na tela.

- Novo módulo **Consulentes**: autocadastro por link/código com aprovação do Pai/Mãe; vê giras abertas, avisos e as orientações/banhos enviados individualmente.
- **Agenda automática**: ao salvar no app, a agenda é publicada na nuvem sem botão.
- **Mensalidade com comprovante**: filho envia, Pai/Mãe valida (lança no Financeiro) e o filho é notificado.
- Convites por link no WhatsApp (QR Code fica para depois). Sem tela de configuração do Supabase para o usuário.
- Rodar no Supabase: `supabase/01_schema.sql` e depois `supabase/02_integracao.sql`. Cache do PWA: meuterreiro-v06000.

## Acessos por módulo e Supabase V0.5.0.0

Nova tela inicial de escolha do módulo: **Pai/Mãe da casa**, **Filhos da casa** e **Cambonos e apoio**, cada um com login e cadastro próprios (e-mail e senha, recuperação de senha por e-mail). Filhos e cambonos se cadastram com o **código da casa** e entram após a **aprovação** do Pai/Mãe.

- **Pai/Mãe**: continua com o app completo. Nova tela **Acessos & Nuvem** (menu lateral; no celular, Mais): código da casa, convite por WhatsApp, aprovar/desativar/remover pessoas, publicar a agenda e avisos.
- **Filhos**: portal com Início, Agenda (calendário), Avisos e Meu cadastro (edita os próprios dados e a senha).
- **Cambonos**: igual ao filho, com materiais e responsável dos eventos.
- Os dados administrativos (financeiro, trabalhos, estoque etc.) continuam locais no aparelho do Pai/Mãe. Na nuvem ficam só cadastros de acesso, agenda publicada e avisos.
- Sem Supabase configurado, o app abre o acesso local como nas versões anteriores.
- O acesso local (login e senha do aparelho) continua disponível em "Entrar com o acesso local deste aparelho".

Configuração: veja `SUPABASE_GUIA.md` e rode `supabase/01_schema.sql` no SQL Editor do Supabase. Preencha `MT_SUPABASE` no `index.html` com a URL e a chave **anon/publishable** (nunca a `service_role`). A pasta `supabase/` e o guia não são necessários na publicação do site.

O cache do PWA foi atualizado (meuterreiro-v05000) e chamadas a outros domínios deixam de ser guardadas em cache.

## Acesso e dados

Os recursos de acesso e plano PRO existentes foram mantidos. Os dados continuam locais ao aparelho; não há sincronização automática entre celular e computador. O catálogo e os trabalhos são incluídos nos dados de backup.

O gerador de códigos PRO não deve ser publicado junto com o aplicativo.

Os relatórios de mudanças e auditoria são entregues separadamente do ZIP de publicação.

## Atualização V0.4.10.2

Listas de categoria e pagamento padronizadas, com campo para opções próprias. Catálogo com busca, categorias, situação, ordenação e exibição compacta. DEMO preenchido neste módulo. Nova aba Financeiro → Trabalhos Espirituais, cobranças à vista ou até 24 parcelas mensais, atraso calculado pelo vencimento e PDF específico. Controle para incluir ou excluir o módulo e cada trabalho da prestação geral, sem remover lançamentos ou alterar saldos. Lembrete de pagamento por WhatsApp com prévia.

Os valores de materiais e bicho no orçamento não geram despesas automaticamente. Orçamentos não são recebimentos. Confirme cada recebimento no Financeiro, informando a data efetiva. O período do resumo usa a data dos lançamentos; a situação de pagamento considera o plano completo.

PDF: após salvar o trabalho, abra a ficha e escolha Gerar PDF / imprimir; na impressão, escolha Salvar como PDF. WhatsApp abre texto para confirmação; para enviar o arquivo PDF, anexe-o manualmente.

## Backup e Proteção V0.4.10.2

Backup completo com box de privacidade e escolha de destino: seletor nativo quando disponível, compartilhamento de arquivo no celular quando suportado e download como alternativa. O app informa separadamente solicitação, gravação e verificação; cancelar não conclui backup. Novos nomes têm horário e identificador.

Backup criptografado com senha própria (mínimo 10 caracteres), sem mudar o acesso local. Aceita o formato protegido antigo com PIN. Verificar arquivo não restaura dados. A restauração apresenta prévia, exige aceite e guarda estado anterior. Retenção: 7 diários, 4 semanais, 6 mensais, 3 manuais e 3 cópias anteriores. Inclusão de pontos no arquivo é opcional.

No Android, os destinos dependem do navegador e dos aplicativos instalados. Quando o app não puder abrir seletor ou compartilhar arquivo, baixe e mova a cópia pelo gerenciador de arquivos. Abra a publicação HTTPS para suporte completo. Guarde uma cópia fora do aparelho.

Excluir toda a conta também apaga pontos internos. Apagar dados operacionais mantém casa/acesso e cria uma cópia anterior. As ações têm aviso, frase de confirmação e aceite.

## Comunicação V0.4.10.3

Dez modelos com parágrafos reais e campos (.......), edição de mensagens salvas, revisão por destinatário e bloqueio de texto incompleto antes do WhatsApp. A data e a hora criam lembrete interno, sem envio automático. Convites de gira continuam usando preenchimento automático por consulente. Mensagens antigas são normalizadas na apresentação e só são substituídas ao salvar a edição.

## Trabalhos Espirituais V0.4.10.4

Ficha reorganizada: etapa e situação do pagamento com cores próprias, "Próximo passo" guiado, linha de etapas clicável e card Pagamento com parcelas. Botão **Receber** (Pix, dinheiro, débito, transferência ou crédito de 1x a 12x com juros opcionais) lança direto como Recebido no Financeiro, inclusive recebimento parcial; **Gerar cobrança** cria pendências futuras. Formulário de novo trabalho em 6 passos com explicações. Financeiro → Trabalhos Espirituais com filtros por situação e painel "Quem cobrar primeiro". Lançamentos do Financeiro geral passam a ter cor por situação (recebido, pendente, vence hoje, vencido, cancelado). O cache do PWA foi atualizado (meuterreiro-v04104).

## Agenda V0.4.11.0

Convidados e participantes em cada compromisso, com busca por nome ou telefone e atalhos para consulentes e filhos da casa. Botão **Avisar** em cada compromisso e **Avisar sobre este dia** no calendário: convite, lembrete ou aviso livre por WhatsApp, em fila "enviar e ir para o próximo", com barra de busca para incluir qualquer contato. Imagem do evento (PNG/JPG) ajustada para story 1080×1920, postagem 1080×1350 ou proporção original, guardada no compromisso e enviada pelo menu de compartilhar do celular (o link do WhatsApp não anexa imagem; sem suporte, a imagem é baixada). Lembretes aos convidados no dia, 1 ou 2 dias antes, com aviso na Agenda e no sino; o envio continua manual. O cache do PWA foi atualizado (meuterreiro-v04110).

## Tour, contatos e modelos V0.4.12.0

**Tour guiado:** convite ao abrir o app (Começar Tour, Vejo depois, Não aparecer novamente), janela para escolher o tour completo ou módulos específicos e destaque passo a passo dos botões de cada tela. Sempre disponível em Configurações → Tour guiado.

**Importar contatos:** em Pessoas, por agenda do celular (navegadores Android compatíveis), arquivo .vcf/.csv ou lista colada, com conferência prévia e detecção de duplicados por telefone e nome.

**Modelos por tipo de evento:** festa, gira e reunião têm convite, lembrete e aviso próprios, editáveis e salvos por tipo.

O cache do PWA foi atualizado (meuterreiro-v04120).

## Enviar para grupo V0.4.12.1

Botão **Enviar para grupo** em Agenda → Avisar e em Comunicação → mensagem: abre o WhatsApp sem destinatário para escolher grupo, lista de transmissão ou vários contatos (nome sai como "pessoal"), com a imagem do evento pelo menu de compartilhar quando disponível. Botão **Copiar** para colar a mensagem onde quiser. Cache do PWA: meuterreiro-v04121.

## Tour Oscar V0.4.13.0

Tour guiado ampliado: explicações completas em todos os módulos (listas do que cada opção faz, como o Financeiro contabiliza, etapas dos trabalhos, situação do estoque, frequência e backup) e **aulas práticas** que abrem o formulário real e explicam campo por campo (pessoa, atendimento, compromisso, lançamento, trabalho espiritual, mensagem e estoque), com "Preencher exemplo". Aula "Como o dinheiro é contabilizado" com os números reais da casa. Durante o tour, o app oferece praticar na hora e retoma de onde parou. Cache do PWA: meuterreiro-v04130.

## Excluir registros V0.4.14.0

Botão **🗑 Excluir** individual nas listas e nos formulários (trabalhos, catálogo, pessoas, lançamentos, eventos, mensagens, estoque, fornecedores, patrimônio, documentos) e **exclusão em lote** (☑ Excluir vários + Selecionar todos). Cada exclusão mostra o impacto antes de confirmar; trabalhos permitem manter ou excluir os lançamentos do Financeiro e o compromisso da Agenda. Ponto de restauração automático antes de exclusões em lote, de lançamentos e de trabalhos.

## Chamadas separadas V0.4.15.0

Cada compromisso aceita **várias chamadas** (abas), com escolha de **quem participa** (atalhos Filhos da casa / Todos / Convidados e consulentes / Marcados na Agenda, categorias e seleção pessoa a pessoa), opção **Separar por categoria**, **Conta para a frequência** por chamada, **Visão geral** e PDF por chamada ou geral. Chamadas antigas migram como "Chamada principal".


## Atualização V0.4.16.0

Reunião online (Google Meet, Jitsi ou outro link) em cada compromisso, com o link na mensagem de WhatsApp. Botões Google Agenda e arquivo .ics, e calendário .ics do mês. Conexão opcional com a conta Google (Configurações → Google Agenda): envio automático de compromissos criados, alterados e excluídos para a agenda "Meu Terreiro" e criação automática da sala do Meet. Requer ID do cliente OAuth (passo a passo no manual) e a origem do GitHub Pages autorizada. Acesso do Google dura cerca de 1 hora; sincronização só de ida.

Para o usuário só tocar em "Entrar com Google": o desenvolvedor registra o app uma única vez no Google Cloud (API Google Calendar + ID do cliente OAuth Aplicativo da Web, origem = endereço do GitHub Pages) e cola o ID na constante G_DEFAULT_CLIENT_ID do index.html.


## Atualização V0.4.17.0

Trabalhos Espirituais: várias propostas de serviço juntas — botão "+ Escolher vários" no passo 3 (marca vários modelos do catálogo, com quantidade) e "Adicionar modelo" agora soma em vez de substituir. Avisos: as 4 janelas do navegador ("meuterreiroapp.com.br diz") foram trocadas por janelas do app; as confirmações de exclusão/cancelamento/PIN/apagar dados/restaurar ficaram mais claras, com botão vermelho nas ações perigosas; mensagens rápidas coloridas, com tempo proporcional ao texto.

## V0.8.1.0 · Barra fixa com 5 botões e "Mais"

No portal de Filhos, Cambonos e Consulentes a barra de baixo mostra no máximo 5 botões. Quando a pessoa tem mais telas (Áreas, Convites, Avisos, Cadastro...), as primeiras ficam na barra e o último botão é **Mais**, que lista o resto. Assim novas permissões e telas cabem sem apertar a barra. O botão Mais fica destacado quando a tela aberta está dentro dele. Não há SQL novo.

## V0.8.0.0 · Módulos na nuvem (painel remoto do Pai/Mãe)

**Rode antes o `supabase/09_modulos_na_nuvem.sql`** (depois do 08).

- Acessos & Nuvem → aba **Módulos na nuvem**: o Pai/Mãe marca quais módulos do aparelho principal (Pessoas, Financeiro, Estoque & Compras, Fornecedores, Patrimônio, Documentos, Comunicação, Trabalhos Espirituais, Festas & Eventos, Relatórios) ficam na nuvem.
- Pelo celular ou por outro computador, entrando com a conta do Pai/Mãe, a mesma aba mostra **Ver na nuvem**: cópia para consulta (somente leitura, sem arquivos e sem dados reservados). Aprovar cadastros, reenviar links e permissões também funcionam de qualquer aparelho.
- Cadastrar e editar continua só no aparelho principal.
- Segurança: um aparelho novo e vazio nunca apaga o que o aparelho principal publicou. Desmarcar um módulo remove a cópia da nuvem.

## V0.7.3.0 · Já possuo cadastro e Reenviar link

- Na tela do convite (escolha do tipo e cadastro) há o botão **Já possuo cadastro · Entrar**, que leva ao login com e-mail e senha. Útil para quem trocou de celular ou reinstalou o app.
- Se o e-mail já tem cadastro, o erro mostra o botão **Já possuo cadastro · entrar com este e-mail**, que abre o login com o e-mail preenchido.
- Pai/Mãe: em Acessos & Nuvem → Pessoas, cada pessoa ativa ou aguardando tem o botão **Reenviar link**, que abre o WhatsApp com o link do módulo certo e a explicação de como entrar com o cadastro que já existe.
- O texto padrão do convite também avisa que quem já tem cadastro deve tocar em "Já possuo cadastro". Não há SQL novo.

## V0.7.2.1 · Convidado não recebe o tour do app do Pai/Mãe

O convite "Quer conhecer o MEU TERREIRO por dentro?" (tour completo com aulas de todas as telas) não aparece mais para Filhos, Cambonos e Consulentes. Eles só veem o tutorial curto do próprio módulo. Não há SQL novo.

## V0.7.2.0 · Aparelho de convidado travado no módulo

Depois que alguém entra por convite (Filho, Cambono ou Consulente), o aparelho fica travado nesse módulo: ao tocar em Sair só aparece o login daquele módulo, sem escolha de outros módulos, sem "Trocar de módulo" e sem o modo "Somente neste aparelho". A conta do Pai/Mãe é recusada nesse aparelho. Para usar o aparelho como Pai/Mãe é preciso apagar os dados do site no navegador (ou usar outro aparelho). Não há SQL novo.

## V0.7.1.1 · Convite trava o módulo

Quem entra por um convite fica no módulo convidado (Filho/Cambono ou Consulente): não há "Trocar de módulo" nem caminho para outros tipos de cadastro, e a tela de senha de Filhos, Cambonos e Consulentes não tem "Não sou eu · entrar com outra conta" (só o Pai/Mãe). O tipo de acesso continua sendo decidido pelo servidor a partir do código do convite. Não há SQL novo.

## V0.7.1.0 · Instalar o app e tutorial por módulo

- Quem chega por um convite vê, na tela de cadastro, o aviso **Instale o aplicativo** com botão Instalar. O texto do convite do WhatsApp também lembra de instalar.
- No portal (Início) o aviso continua até a pessoa instalar ou tocar em "Agora não" (volta a aparecer depois de 3 dias).
- **Tutorial curto no primeiro acesso**, de acordo com o módulo: Filho/Cambono (Início, Agenda, Mensalidade, Áreas e Convites só se liberados, Cadastro) e Consulente (Giras, Orientações, Cadastro). Reabre em "Como usar o app". Não há SQL novo.

## V0.7.0.1 · Leitura dos Termos e da Privacidade

Na tela de cadastro, os links dos Termos de Uso e da Política de Privacidade abrem o texto completo por cima da tela, com o botão "Li e aceito" que marca a caixa de aceite. Não há SQL novo.

## V0.7.0.0 · Permissões de todas as áreas por pessoa

**Rode antes o `supabase/08_areas_do_app.sql`.**

- Aba Permissões: lista **todas as pessoas cadastradas** (com ou sem conta online) e as funções liberadas para cada uma. Em "Permissões" o Pai/Mãe marca o que a pessoa pode usar: agenda, convites, cadastros e as áreas Pessoas, Financeiro, Estoque & Compras, Fornecedores, Patrimônio, Documentos, Comunicação, Trabalhos Espirituais, Festas & Eventos e Relatórios.
- As áreas liberadas aparecem na aba **Áreas** do portal da pessoa, somente leitura, atualizadas automaticamente. O servidor só entrega a área a quem tem a permissão. Backup e Configurações ficam só com o Pai/Mãe.
- Quem ainda não tem conta: as permissões ficam salvas e são aplicadas quando a pessoa entra pelo convite e é aprovada.
- Pessoas: "Permissões" e "Excluir cadastros" na mesma linha de Cadastro | Frequência. Todas as caixinhas do painel com o mesmo tamanho.

## V0.6.3.2 · Pessoas

Os botões "Permissões" e "Excluir cadastros" agora ficam na mesma linha das abas Cadastro | Frequência.

## V0.6.3.1 · Senha a cada abertura (conta online)

Ao fechar o app e abrir de novo, a conta online (Pai/Mãe, Filhos, Cambonos, Consulentes) pede a senha novamente. A senha é conferida no próprio aparelho (funciona sem internet) e recarregar a página com o app aberto não pede de novo. "Não sou eu" sai da conta. Sessões antigas pedem a senha uma vez para ativar. Não há SQL novo.

## V0.6.3.0 · Permissões, convites delegados, rascunho e quadro de avisos
**Rode o SQL `supabase/07_permissoes_convites.sql` no Supabase antes de publicar.**
- **Permissões** (botão na tela Pessoas e aba em Acessos & Nuvem): tabela com o que cada filho/cambono pode ver ou fazer, lista de todas as funções do app e o que fica só no aparelho do Pai/Mãe.
- **Convites e cadastros delegados:** o Pai/Mãe libera "Enviar convites" e/ou "Validar novos cadastros" para uma pessoa de confiança. Ela ganha a aba *Convites* no portal. O servidor recusa quem não tem a permissão; quem aprova fica registrado ("Aprovado por …") e o Pai/Mãe é avisado.
- **Convites:** busca de pessoa cadastrada (abre o WhatsApp direto no número dela) e botão "Escolher contato no WhatsApp" para quem ainda não tem cadastro. Código da casa bloqueado no cadastro por convite.
- **Agenda:** cada compromisso tem "Quem vê na agenda online" (padrão, todos, só equipe, rascunho), janela opcional "Aparece a partir de / Some em" (compromisso avulso) e botão **Publicar agora**.
- **Novos tipos:** Trabalho voluntário, Ação social, Curso e estudo, Palestra, Bazar e Avulso (pontual); é possível criar tipos próprios em Acessos & Nuvem → Plano e sincronização.
- **Quadro de avisos:** público por checkbox (filhos, cambonos, consulentes), janela de exibição, fixar no topo. O quadro e a aba Avisos só aparecem quando há aviso ativo para a pessoa.


## V0.9.0.0 · Aniversários, aberto/fechado, Senhas e Presença por QR
- **Botões**: os atalhos da chamada ("Filhos da casa", "Todos"…) agora ficam marcados (dourado com ✓) e todos os botões mostram o toque.
- **Aniversários**: entram sozinhos na Agenda, o ano todo (atual e próximo), a partir do campo Nascimento do cadastro. Filhos e cambonos veem; consulentes não.
- **Aberto/Fechado**: no compromisso (gira, festa, trabalho) escolha "ABERTO ao público" ou "FECHADO". Só os abertos aparecem para consulentes. A Agenda mostra 🌐 Aberta / 🔒 Fechada.
- **Senhas por QR** (Acessos & Nuvem → Senhas e Presença): QR único impresso na porta; o Pai/Mãe abre as senhas da gira (numeração do 1, limite opcional) e chama a próxima. O número é gerado no servidor com trava (nunca repete) e cada WhatsApp recebe uma senha por gira.
- **Presença por QR**: QR fixo na parede; filho/cambono lê com o app e a presença do dia é registrada (uma por dia). Modo "só quando eu abrir a chamada" (padrão, mais seguro) ou "sempre aberta". Entra também na Frequência da gira do mesmo dia.
- **Supabase**: rodar `supabase/10_senhas_e_presenca.sql` (depois do 09).

## V0.9.1.0 · Estoque mais claro, aula completa e Permissões explicadas
- **Estoque**: a barra de filtros e botões fica sempre visível ao rolar. "Selecionar reposição" virou **Marcar o que está acabando**; "Lista de reposição" virou **Lista de compras**; "Limpar seleção" virou **Desmarcar tudo**. Cada botão tem uma dica e há o quadro "Para que serve cada botão".
- **Aula de Estoque** (Tutorial → Estoque & Compras): 17 passos, do cadastro ao pedido, com mínimo/ideal, contagem, cotação, recebimento, festas e rotina.
- **Permissões**: tela separada em **👁 SÓ VER** e **✏️ PODE ALTERAR**, com legenda e descrições detalhadas.

## V0.9.2.0 · Aulas de acordo com as permissões
No app de cada filho/cambono há a aba **Aulas** (em Mais) e o cartão "🎓 Aulas" no Início. Cada permissão liberada abre sozinha a aula dela: Estoque (aula completa, 10 passos), Financeiro, Pessoas, Fornecedores, Patrimônio, Documentos, Comunicação, Trabalhos, Festas, Relatórios, Materiais, Agenda (criar/editar), Convites e Validar cadastros. Todos têm "Como usar o app". Aula nova aparece com a etiqueta "Nova" e um número no menu. Não precisa de SQL novo.

## V0.9.3.0 · Confirmar alterações (Cancelar / Salvar) e quem alterou
- Ao salvar compromisso, pessoa, lançamento, item de estoque, fornecedor, bem, documento ou mensagem, abre o aviso **Confirmar alterações**, com o que mudou (antes → depois) e para onde vai (☁️ nuvem para todos ou 📱 só neste aparelho). Botões **Cancelar alterações** (desfaz tudo) e **Salvar alterações** (confirma e atualiza a nuvem). Enquanto o aviso está aberto, nada vai para a nuvem. Dá para desligar com "Não mostrar este aviso de novo".
- A Agenda marca "✏️ Nome · data" nos compromissos alterados por filhos/cambonos. Onde ver quem alterou: Acessos & Nuvem → Agenda (aguardando aprovação, decididas e histórico) e Backup & Proteção (registro de auditoria).

## V0.10.0.0 · Financeiro da tesouraria (por partes, na nuvem)
- **Permissões do Financeiro por parte** (Acessos & Nuvem → Permissões): *Contas a pagar*, *Contas a receber*, *Mensalidades* (cada uma "só ver" ou "lançar e dar baixa") e *Saldo do caixa* (só ver). Quem recebe só "contas a pagar" nem vê as outras partes.
- **Portal da tesouraria** (Áreas → Financeiro): lista em aberto/pagas/todas, ➕ Lançar, ✔ Marcar paga/recebida e ✖ Cancelar (nada é apagado; cancelar exige motivo).
- **Pai/Mãe vê na hora**: aviso a cada lançamento, baixa ou cancelamento; tudo em "Quem fez o quê". O app importa os lançamentos sozinho, com o nome de quem fez.
- **Limite de valor**: lançamentos acima do limite definido esperam a aprovação do Pai/Mãe (Quem fez o quê → Aprovar/Recusar).
- **Supabase**: rodar `supabase/12_financeiro_tesouraria.sql` (depois do 11).

## V0.11.0.0 · Módulos que a equipe pode alterar + aulas junto das permissões
- Novas permissões **"pode alterar"** (Permissões → Organização da casa): **Pessoas** (secretaria: nome, função, telefone, WhatsApp, nascimento, situação), **Fornecedores**, **Patrimônio**, **Documentos** (só o registro), **Comunicação** (mensagens programadas), **Trabalhos** (ajustes de data, hora, local, responsável, observações) e **Festas e eventos**. Dados reservados (endereço, documentos, valores e itens dos trabalhos, arquivos) nunca vão para a nuvem.
- As mudanças chegam sozinhas ao app do Pai/Mãe, com o nome de quem fez, e aparecem em **Quem fez o quê**. Ninguém apaga: muda a situação.
- **Aulas junto das permissões**: cada permissão libera a aula dela no celular da pessoa (Estoque pelo celular, Tesouraria, Pessoas, Fornecedores, Patrimônio, Documentos, Comunicação, Trabalhos, Festas). A aula de "consulta" só aparece para quem não pode alterar.
- **Aulas para o Pai/Mãe** (Permissões): Delegar com segurança, Tesouraria passo a passo, Módulos que a equipe altera, Quem fez o quê.
- **Supabase**: rodar `supabase/13_modulos_da_equipe.sql` (depois do 12).

## V0.11.1.0 · Aula completa de Acessos & Nuvem
- **🎓 Aula completa: Acessos & Nuvem** (botão no topo de Acessos & Nuvem e em Permissões): 17 capítulos, com sumário, barra de progresso e Anterior/Próximo. Cobre o que é a nuvem, o que vai e o que nunca vai, quem é quem, todas as abas (Convidar, Pessoas, Permissões, Módulos na nuvem, Senhas e Presença, Quem fez o quê, Agenda, Pagamentos, Avisos, Plano), segurança, rotina e problemas comuns.
- Não precisa de SQL novo.

## V0.11.2.0 · Mensalidade ligada com segurança e sem SQL na tela do usuário
- Ao aprovar uma pessoa, o app **liga sozinho** a conta ao cadastro em Pessoas quando o nome ou o WhatsApp são iguais.
- Quando não liga, aparece o aviso amarelo **"Sem vínculo"** (com sugestão e botão Vincular) e um resumo no topo da aba Pessoas.
- Depois de ligar, o app mostra o que está certo ou o que falta (Mensalista, valor, cobrança ligada).
- Nova aula: capítulo **"Mensalidade: como ela chega ao filho"** (agora são 18 capítulos).
- Nenhuma tela mostra SQL ou termos técnicos: erros de servidor viram "Esta parte ainda está sendo ativada. Avise o suporte" (Pai/Mãe) ou "Avise o Pai/Mãe da casa" (demais pessoas).
- Não precisa de SQL novo. A ordem dos SQL continua só no SUPABASE_GUIA.md (uso do desenvolvedor).

## V0.11.2.1
- Corrigido: ao abrir o app com a sessão online expirada, aparecia "Não encontramos o seu cadastro" com texto técnico. Agora volta para a tela de entrada para fazer login de novo.

## V0.11.3.0
- Avisos do vínculo agora têm botão que leva direto à correção (Corrigir mensalidade, Abrir Configurações, Escolher agora, Ligar agora).
- Legenda "O que você pode liberar" separada por cores suaves (Só ver em verde, Pode alterar em amarelo) com linhas alternadas.
- Explicação curta sob o campo "Vínculo com Pessoas".

## V0.12.0.0 · Aulas práticas guiadas pela tela
- Todas as aulas do Terreiro Conectado agora são **aulas práticas**: o app escurece a tela, destaca o botão real, explica e pede para a pessoa tocar nele (ou toque em Próximo e o app toca por ela).
- Vale para a aula de Acessos & Nuvem (27 passos), as 4 aulas do Pai/Mãe e todas as aulas dos filhos, cambonos e tesouraria (Estoque, Financeiro, Agenda, Convites, módulos etc.).
- Não precisa de SQL novo.

## V0.12.1.0 · Trabalhos Espirituais: entrada, parcelas, quitar, editar e despesas
- **Combinar entrada e parcelas**: entrada (adiantamento) + N parcelas com valor e data editáveis; o que sobrar fica em aberto.
- **Quitar tudo**: baixa o valor total de uma vez, com desconto opcional.
- **Editar sempre**: toda parcela/entrada/despesa tem botão Editar, mesmo depois de lançada; valores do trabalho também podem ser alterados.
- **Despesas do trabalho**: caixa na ficha com gasto, a pagar e resultado; lançar, "salvar e lançar outra", marcar como paga, editar.
- **Aula prática** completa do módulo (botão "Começar a aula" na lista e "Aula prática" na ficha).
- Não precisa de SQL novo.

## V0.12.1.2 · Botão Ver senha
- Todo campo de senha (app, portal e Gerador de Planos) ganhou o botão "Ver" para mostrar/ocultar o que está sendo digitado.

## V0.12.2.0 · Aba Despesas nos Trabalhos Espirituais
- Nova aba **Despesas** ao lado do Catálogo de serviços: **catálogo de despesas** (itens com tipo, valor sugerido e fornecedor), **despesa avulsa** (sem trabalho ou ligada a um trabalho) e lista de todas as despesas com filtro.
- Quadros: gasto pago, a pagar, avulsas, recebido e resultado.
- Ao lançar despesa dentro de um trabalho, dá para escolher o item do catálogo e preencher sozinho.
- Tudo entra no Financeiro (centro de custo Trabalhos Espirituais). Sem SQL novo.

## V0.12.2.1 · Criar conta na hora (Trabalhos Espirituais)
- Quando a casa ainda não tem conta (Caixa/Pix/Banco), ao tocar em Receber o app oferece **Criar conta** ali mesmo, sem sair da tela.
- Aviso de "Concluir com valor em aberto" agora aponta para Receber/Quitar tudo.

## V0.12.3.0 · Erros na frente e Financeiro mais simples
- Aviso de campo faltando agora aparece **na frente, dentro da janela**, com o campo destacado em **vermelho**, mensagem embaixo dele e cursor já posicionado. A janela não fecha e nada se perde.
- Vale para o Financeiro e para todas as janelas dos Trabalhos Espirituais.
- **Novo lançamento** simplificado: O que é, Valor, Descrição, Data, Situação, Conta e Categoria. Vencimento, centro de custo, fundo, pessoa e evento ficam em "Mais opções".
- A Situação acompanha o tipo (Despesa: Pago/Pendente; Receita: Recebido/Pendente) e a conta de transferência só aparece em Transferência.
- Sem SQL novo.

## V0.12.4.0 · Contas e centros de custo cadastráveis
- Financeiro → **Caixa & Bancos**: botão **Nova conta** (nome, tipo e saldo inicial), com Editar e Excluir. Ex.: Caixa do terreiro, Conta Camila, Poupança.
- Financeiro → **Centros de custo**: botão **Novo centro de custo**, com Editar (renomeia também os lançamentos antigos) e Excluir.
- Conta ou centro com movimentação não pode ser excluído (só renomeado). Sem SQL novo.

## V0.12.5.0 · Despesas previstas no catálogo de serviços
- No **Novo serviço do catálogo** há a seção **Despesas previstas**: marque itens do catálogo de despesas e ajuste o valor. Mostra custo previsto e sobra prevista.
- O cartão do serviço mostra despesas previstas e a sobra.
- No trabalho criado a partir do serviço, o botão **Lançar despesas previstas** cria todas como "a pagar" de uma vez. Sem SQL novo.

## V0.12.6.0 · Despesas em lista (quantidade, unidade e valor por unidade)
- Cadastro de despesas: nova opção "Vendido por" (Unidade, Caixa, Maço, Peça, Pacote, Kg, Litro, Par, Dúzia, Saco, Metro, Garrafa, Lata, Serviço).
- Serviço do catálogo: despesas previstas com quantidade, unidade, valor por unidade e soma do item; custo previsto e sobra.
- Lançar despesas (trabalho ou avulsa): lista de itens (escolhe do catálogo ou digita), soma de cada item e total; salva uma despesa por item.
- Despesas previstas lançadas respeitam quantidade × valor por unidade; linhas mostram "5 un × R$ 5,00".
- Máscara de valor (5 → 0,05) nos campos de valor; valores usam a máscara de ocultar valores.
- Não exige SQL novo.

## V0.13.0.0 · Aviso "Este registro acabou de ser alterado"
- Aparelho do Pai/Mãe: ao salvar uma janela aberta, se o registro mudou por trás (alteração vinda da nuvem/equipe), aparece aviso na frente com o que mudou e quem mudou. Opções: Ver como ficou / Salvar mesmo assim / Voltar. Vale para todos os módulos (compara o registro da janela com o atual).
- Duas janelas do app no mesmo aparelho: a que ficou velha não grava por cima da outra; aparece aviso para recarregar, e barra no topo quando outra janela salva.
- Portal da equipe: antes de gravar, confere na nuvem. Agenda (editar/cancelar), propostas de agenda, pagamentos, Financeiro (baixa, cancelar, aprovar), cadastros da equipe e estoque. Se já foi tratado por outra pessoa, avisa e atualiza a tela.

## V0.13.1.0 · Trava de edição simultânea dentro do banco
- Novo `supabase/14_trava_edicao_simultanea.sql` (rodar depois do 13): função `mt_guardar` confere e grava na mesma operação (linha travada), sem alterar as funções antigas. Cobre agenda, propostas, pagamentos, Financeiro (baixa/cancelar/aprovar), cadastros da equipe e estoque.
- O app usa a trava do banco quando existir; se o SQL ainda não foi rodado, continua com a conferência feita pelo app.

## V0.14.0.0 · Conectar minha casa, teste de 60 dias e cortesia
- **Assistente "Conectar minha casa"** (cartão na Inicial e em Plano & Assinatura para quem usa só no aparelho): uma tela só, com nome da casa, responsável, WhatsApp e e-mail já preenchidos. Cria a conta online com o código de liberação e mantém todos os dados e o acesso local. Botão "Ainda não tenho o código" abre o WhatsApp. Erros aparecem na frente, com o campo em vermelho.
- **Teste grátis de 60 dias** (antes 30). Quem já estava em teste ganha até completar 60 dias desde o início.
- **Um plano só na prática:** o plano online da casa (Terreiro Conectado) passa a valer como licença do app; a tela mostra "Conectado ativo".
- **Cortesia (Gerador, privado):** botões "+30 dias" e "+60" em cada casa; pacotes "Teste 60 dias" e "Cortesia 30 dias"; e gerador de código PRO por aparelho (para quem ainda não conectou).
- **SQL novo:** `supabase/15_teste_60_e_cortesia.sql` (rodar depois do 14).

## V0.15.0.0 · Plano único e primeira tela simples
- **Primeira tela com um caminho só:** "Entrar" (qualquer papel; o app abre o módulo certo pela conta), "Primeira vez: criar a conta da minha casa" e "Tenho um código de convite" (escolhe Filho, Cambono ou Consulente e vai direto ao cadastro). Quem já usa só no aparelho vê "Entrar na minha casa".
- **Plano & Assinatura:** o Terreiro Conectado fica em destaque; o Plano PRO fica recolhido em "Prefere usar só neste aparelho". Textos de 30 dias corrigidos para 60.
- **Aviso de vencimento leva direto à renovação:** faixa na Inicial com "Renovar agora" (código MT-XXXX-XXXX) e "Pedir código no WhatsApp". Quem ainda não conectou vê "Renovar ou conectar a casa".
- Não exige SQL novo.

## V0.17.0.0 · Implantação guiada para casa grande
- **Importar pessoas da planilha:** botão "Importar planilha" em Pessoas e na Implantação. Cola as linhas copiadas do Excel/Google Planilhas ou escolhe um arquivo .csv; reconhece colunas por nome (Nome, WhatsApp, Nascimento, E-mail, Grupo, Tipo) ou pela forma do dado. Mostra a lista para conferir; já cadastradas (mesmo nome ou telefone), repetidas e sem nome ficam de fora. Planilha modelo para baixar.
- **Convidar várias pessoas:** lista quem tem WhatsApp e ainda não tem conta; um toque por pessoa abre o WhatsApp com a mensagem e o link prontos; contador "X de Y convidadas", botão "Enviar para a próxima" e o app lembra quem já recebeu.
- **Implantação da casa (Acessos & Nuvem):** passo a passo com barra de progresso (casa conectada, cadastrar pessoas, convidar, aprovar, permissões, primeira gira) e botão direto em cada passo.
- Não exige SQL novo.

## V0.18.0.0 · Backup na nuvem criptografado
- Em **Backup & Proteção** (Pai/Mãe conectado): "Enviar backup agora". O arquivo é trancado no aparelho com uma **senha do backup** (mín. 10 caracteres) antes de sair; o servidor só guarda o arquivo trancado. Ficam as 5 últimas cópias.
- **Restaurar em outro aparelho:** entrar com a conta, abrir Backup & Proteção, tocar em Restaurar, digitar a senha, conferir e confirmar (o app guarda uma cópia de segurança antes de substituir).
- **Exige SQL novo:** `supabase/16_backup_nuvem.sql` (rodar depois do 15).

## V0.19.0.0 · Sua opinião (questionário dentro do app)
- Cartão "Sua opinião vale muito" na tela inicial de **todos os níveis** (Pai/Mãe, filho, cambono, consulente), com perguntas do jeito de cada um: nota de 0 a 10 (NPS), perguntas de escolher e um recado opcional.
- **Responde uma vez só:** depois de enviado, nunca mais aparece (a resposta fica registrada por pessoa). "Agora não" esconde por 3 dias; se adiar de novo, 14 dias; depois, 30.
- No **Gerador**: nova seção "O que os usuários responderam" com NPS, média e cada resposta por casa e por nível.
- **Exige SQL novo:** `supabase/17_opiniao_usuarios.sql` (rodar depois do 16).

## V0.19.1.0 · Despesas da casa e relatório de despesas
- **Financeiro → nova aba "Despesas":** lance gastos do dia a dia (detergente, limpeza, gás, luz…) com lista de itens (quantidade, unidade, valor por unidade), "Já paguei" ou "Vou pagar depois". Itens já cadastrados (catálogo da casa) entram com um toque. Mostra gasto pago, a pagar, maior gasto, "Para onde foi o dinheiro" (por tipo, com barras) e a lista com filtros (tipo, origem, situação). Respeita o filtro de período do topo do Financeiro. Botão **Relatório (PDF)**.
- **Trabalhos Espirituais → Despesas:** novo bloco "Acompanhamento e relatório" com período, despesas por tipo e **Relatório (PDF)**.
- Tudo entra no Financeiro como despesa (saldos, contas a pagar e centros de custo continuam certos).
- Não exige SQL novo.

## V0.19.2.0 · Abas sem corte
- No computador, as abas (Financeiro etc.) passam para a linha de baixo em vez de ficarem cortadas. No celular continuam rolando para o lado, agora com barra visível e um esmaecido na ponta que mostra que há mais opções.

## V0.19.3.0 · Trocar origem da despesa
- Em Financeiro > Despesas e em Trabalhos Espirituais > Despesas, cada despesa tem o botão **Trocar origem**: passa a despesa da casa para um trabalho (ou para "Trabalhos, avulsa") e vice-versa, muda o tipo e o nome. Valor, data e conta não mudam; os totais dos dois lados se ajustam.
- Não exige SQL novo.

## V0.20.0.0 · Cadastro de consulentes por QR Code
- **Pessoas → "QR de cadastro de consulentes"** (Pai/Mãe, casa conectada): mostra o QR e o link, **imprime o cartaz** para deixar na casa, copia o link e busca cadastros na hora.
- **Página pública `cadastro.html`:** o consulente lê o QR e preenche **nome completo, e-mail, telefone e data de nascimento** (com autorização de uso dos dados). Não cria conta nem senha. Erros aparecem em vermelho no campo.
- O cadastro **chega sozinho** em Pessoas → Consulentes (e um aviso na Inicial). Daí valem os recursos de sempre: mensagem pelo WhatsApp, convite para a gira, agendar atendimento. Mesmo telefone ou e-mail não duplica.
- Depois de recebido no app, o cadastro é **apagado da nuvem** (os dados ficam só com a casa). Limite de 200 cadastros por dia por casa, contra abuso.
- Correção no `sw.js`: abrir páginas como `cadastro.html` ou `manual.html` não sobrescreve mais o cache do app.
- **Exige SQL novo:** `supabase/18_cadastro_consulentes_qr.sql` (rodar depois do 17).
- Observação: `cadastro.html` tem a chave pública do Supabase escrita dentro; se um dia trocar a chave do projeto, troque nos dois lugares (`index.html` e `cadastro.html`).

## V0.20.1.0 · Aviso claro ao buscar cadastros do QR
- "Buscar cadastros agora" agora explica o resultado: novos cadastros, cadastro de quem já estava em Pessoas (mesmo telefone ou e-mail, não duplica e completa e-mail e nascimento que faltavam), nenhum cadastro novo, ou o motivo do erro (casa não conectada, SQL 18 não rodado, sem conexão).
- Não exige SQL novo além do 18.

## V0.20.2.0 · Botão "Novos cadastros pelo QR"
- Em Pessoas aparece o botão **🆕 Novos cadastros pelo QR (N)** quando há cadastros novos, e o aviso na Inicial leva para a mesma lista. Cada novo consulente tem **WhatsApp** (boas-vindas pronta) e **Já vi**; no rodapé: **Buscar agora**, **Marcar todos como vistos** e **Convidar para a gira**.
- Não exige SQL novo além do 18.

## V0.20.3.0 · Filhos da casa e status das mensalidades
- Pessoas: novo botão "Filhos da casa" (filhos, adjuntos e dirigentes da casa).
- Financeiro > Mensalidades: "A vencer · em N dias", "Vence hoje", "Atrasada · N dias", "Em dia"; novos filtros A vencer e Atrasadas.
- Não precisa de SQL novo.

## V0.21.0.0 · Instalar no iPhone, mesma conta em qualquer navegador, onde ficam os dados
- Guia de instalação por aparelho (iPhone Safari/Chrome, navegador do WhatsApp/Instagram, Android, computador) + faixa "Como instalar" na tela de entrada.
- Aparelho/navegador novo do Pai/Mãe: depois do login o app oferece restaurar o backup da nuvem (ou explica como enviar o backup do aparelho antigo).
- Backup automático diário (opcional, senha guardada só no aparelho). Nunca envia se o aparelho estiver vazio.
- Cartão "Onde estão os seus dados" em Backup & Proteção. Aviso do Safari do iPhone. Pede armazenamento persistente.
- Sem SQL novo.

## V0.21.1.0 · Senha do backup mais simples + esqueci minha senha
- Backup na nuvem: opção "usar a mesma senha da minha conta" (mínimo 8 caracteres); depois de enviar, oferece mandar a senha por WhatsApp ou e-mail para o próprio Pai/Mãe.
- "Esqueci minha senha": botão de suporte pelo WhatsApp se o e-mail não chegar. Sem SQL novo.

## V0.21.2.0 · Falar com o suporte
- Botão "Falar com o suporte" em Mais (Pai/Mãe), na área do filho/cambono/consulente e na tela de entrada. Abre o WhatsApp do suporte (MT_CONTATO) com mensagem pronta: "enviada pelo app MEU TERREIRO", nome, casa, módulo, e-mail, versão e aparelho.
- Para trocar o número do suporte: constante `MT_CONTATO` (no `mt-cloud.js` e no `index.html`).

## V0.21.3.0 · iPhone/Safari firme + instalar no Mac
- iPhone: campos com 16px (Safari não dá mais zoom ao tocar), sem rolagem lateral, altura certa com a barra do Safari (dvh), barra de status preta no app instalado, nome do ícone "Meu Terreiro", rolagem do fundo travada com janela aberta, ajuste para telas de 320px.
- Mac: passo a passo para Safari (Arquivo → Adicionar ao Dock), Chrome, Edge e aviso para Firefox. Cartão "Instalar o app" em Mais.
- Sem SQL novo.

## V0.21.4.0 · "Agenda & Giras" agora se chama "Agenda Geral"
- Nome trocado no menu, telas, tutoriais e manual.

## V0.21.5.0 · Regras de Frequência + ajuda em cada janela
- Botão "Regras e meta" agora é "Regras de Frequência".
- Cada janela principal abre com uma faixa azul "Para que serve esta janela" (o que faz, onde fica, ajuda você a). Dicionário `HELP` no `mt-cloud.js`: para explicar mais um botão/janela, é só acrescentar uma linha.
- Botões ganham dica ao encostar o mouse ou segurar o dedo. Sem SQL novo.

## V0.22.0.0 · Criptografia reforçada
- Backups (arquivo e nuvem): AES-256-GCM + PBKDF2-SHA256 com 600.000 iterações (antes 120.000), valor gravado no backup; backups antigos continuam abrindo.
- Cartão "Onde estão os seus dados" mostra a proteção em uso.
- Sem SQL novo.

## V0.22.1.0 · Correção de permissões no modo online
- Novo `supabase/19_corrige_leitura_tabelas.sql`: libera a leitura das tabelas estoque_itens, estoque_mov, fin_lancamentos, fin_config e mod_registros (antes davam permission denied/403).
- Sem mudança de tela. Requer rodar o SQL 19.

## V0.22.2.0 · Proteção contra cópia
- Aviso de direitos autorais visível na tela de entrada e no rodapé do menu.
- Novo processo de publicação: o arquivo que vai para o GitHub é compactado (nomes de variáveis internas embaralhados), dificultando copiar e reaproveitar o código. O comportamento do app não muda.
- Recomendação aplicada: ver `COMO_PUBLICAR.md` — o que publicar no GitHub público e o que manter fora (SQL, mt-cloud.js/css, README técnico).

## V0.22.3.0 · Planos por tamanho da casa
- Tela Plano & Assinatura e o pop-up de ativação agora pedem o tamanho da casa (até 15 / até 40 / até 100 / acima de 100 pessoas) antes do período, com preço próprio por tamanho e desconto automático em 6 e 12 meses (~17% e ~27%).
- Mensagem do WhatsApp de solicitação de código passou a incluir o tamanho da casa escolhido, além do período e valor.
- Nova página pública `planos.html` (link "Ver tabela de planos completa" na tela Plano & Assinatura): apresenta os 4 tamanhos lado a lado, com a casa "Até 40" destacada como mais escolhida, selo "Preço de lançamento" no mensal, banner de 7 dias grátis do Terreiro Conectado e botão único que abre o WhatsApp já com tamanho, período e valor preenchidos. Pensada para ser usada também no site de divulgação.
- Sem SQL novo.

## V0.22.3.1 · Correção: tela "Plano & Assinatura" não abria
- Corrigido um bug (já existente no app antes desta rodada de mudanças) em que a tela "Plano & Assinatura" — acessada por Configurações → Plano & Assinatura → Abrir — ficava presa na tela "Mais" em vez de mostrar os planos. A causa era uma função de navegação duplicada no código; a versão antiga e incompleta estava sobrescrevendo a correta.
- Com a correção, a tela de planos (com os 4 tamanhos de casa e os 3 períodos, preços e botão do WhatsApp) agora abre normalmente por esse caminho.
- O pop-up "Ver plano"/"Ativar PRO" (que abre direto pelo botão na tela "Mais") não tinha esse problema e continua funcionando como antes.
- Sem SQL novo.


## V0.22.3.3 — Verde Imperial

- Modernização visual aprovada: desktop, celular, formulários, botões, menus, cards, modais, acesso e portal conectado.
- Páginas auxiliares (planos, cadastro, questionário, manual, termos e privacidade) alinhadas à identidade.
- Mantidos os elementos, eventos, fluxos, rotas, armazenamento, schema 8 e regras funcionais da V0.22.3.1.
- Identificador do cache PWA atualizado; nenhum procedimento de migração de dados foi introduzido.
- Testes estáticos realizados; renderização e testes funcionais em aparelhos reais pendentes.

## V0.22.4.0 — Novo layout
- Novo layout em todo o aplicativo, com as ilustrações da casa; botões sem emojis.
- Financeiro, Trabalhos Espirituais, Festas & Eventos e Estoque & Compras redesenhados (computador e celular).
- Festas: confirmados/pendentes marcados manualmente e planejamento com itens marcáveis.
- Nova aula prática guiada em Festas & Eventos.
- Sem arquivo SQL novo. Schema 8 mantido. Cache do service worker: meuterreiro-v22400.

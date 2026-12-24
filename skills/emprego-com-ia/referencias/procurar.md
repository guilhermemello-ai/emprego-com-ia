# Procurar

Coletar, tirar repetida e tirar vencida é trabalho de código, sem IA. Se der para automatizar, automatize, e leia só o texto do que sobrou.

## 1. Os nomes do cargo

O mesmo trabalho tem vários nomes, e os sites não juntam. Na Gupy, em 14 dias de dezembro de 2026, "auxiliar administrativo" trazia 193 vagas e "assistente administrativo", 227, sem nenhuma em comum.

Antes da primeira busca, monte a lista: pesquise um nome, leia uns 20 anúncios e anote os títulos que descrevem a mesma tarefa. Inclua abreviação ("aux.", "assist."), "pessoa vendedora" e o nome em inglês, quando for tecnologia. Fique com cinco a dez nomes. Mostre a lista para a pessoa, porque ela conhece os nomes da área. Revise toda semana.

## 2. Onde procurar

Nenhum site tem tudo. Em 23/12/2026, cinco buscas (cinco cidades, quatro profissões, vagas de três dias) deram 108 vagas diferentes: 85% apareciam em um site só, e o maior deles, o LinkedIn, tinha metade.

São três portas. Use as três. Na primeira busca, passe por todos os sites da primeira tabela, um por um, e conte para a pessoa quantas vagas vieram de cada um e qual não abriu. Não pare no terceiro porque já achou vaga boa.

### Porta 1: a busca aberta dos sites

Não precisa de login. Troque NOME, CIDADE e UF.

| Site | O que ele tem de bom | Busca, da mais nova para a mais antiga |
|---|---|---|
| LinkedIn | o maior volume | `https://www.linkedin.com/jobs/search?keywords=NOME&location=CIDADE, ESTADO, Brasil&f_TPR=r86400&distance=0` (últimas 24 horas). Remoto no Brasil: `?keywords=NOME&geoId=106057199&f_WT=2&f_TPR=r86400` |
| InfoJobs | empresa pequena e média, salário na lista | `https://www.infojobs.com.br/vagas-de-emprego-NOME+DO+CARGO-em-CIDADE,-UF.aspx?campo=griddate&orden=desc`. Remoto: `vagas-de-emprego-NOME-trabalho-home-office.aspx` |
| Catho | salário na lista; candidatar-se é grátis | `https://www.catho.com.br/vagas/NOME-DO-CARGO/CIDADE-UF/?order=dataAtualizacao` |
| Gupy | empresa média e grande, com data e prazo | `https://portal.gupy.io/api/job-search/jobs?jobName=NOME&city=CIDADE&limit=100&offset=0` devolve os dados prontos. Remoto: `&workplaceType=remote` no lugar da cidade |
| Sólides | empresa pequena; a página já traz as perguntas da candidatura | `https://vagas.solides.com.br/vagas/CIDADE-UF/NOME-DO-CARGO` |
| Vagas.com | empresa grande | `https://www.vagas.com.br/vagas-de-NOME-DO-CARGO-em-CIDADE?ordenar_por=mais_recentes` |
| Indeed | empresa pequena, salário na lista | `https://br.indeed.com/jobs?q=NOME&l=CIDADE, UF&fromage=1&sort=date`. Costuma barrar: tente o navegador uma vez e, se não abrir, use a porta 2 |

**No LinkedIn, comece pela página pública, sem login.** Ele costuma barrar a leitura simples depois das primeiras vezes. Quando barrar, abra no navegador, na mesma hora, já com o endereço completo da busca, e leia a lista de lá: isso vale também para a busca de toda manhã. A lista mostra até 60 vagas de uma vez, e muitas não têm nada a ver com o cargo, então separe pelo título. O texto de cada vaga também abre, mas ele limita depois de umas cinco seguidas: leia só o das que passaram no corte ou ache a mesma vaga na página da empresa. Se ela quiser conectar a conta dela, pode. Diga uma vez que a conexão não é oficial, que o LinkedIn é contra robôs e que a escolha é dela. Com a conta conectada, leia poucas vagas por vez e não mande convite nem mensagem sem ela.

**Na Onihub, a chamada do navegador é esta:** `browser` com `action: "start"`, `url` com o endereço completo da busca e `goal`. Nunca só com o `goal`: na rotina, sem o `url`, ele responde que não há quem confirme e não abre. Se isso acontecer, chame de novo com o `url`.

**Se a página vier só com os filtros, sem as vagas,** o site abriu e a leitura é que falhou: baixe o mesmo endereço por código e tire a lista do HTML, ou abra no navegador. Acontece com InfoJobs e Sólides.

**Se um site barrar,** abra o mesmo endereço no navegador antes de desistir dele. Se não abrir nem assim, vá para a porta 2 e diga à pessoa qual foi. Não insista mais que isso.

### Porta 2: o alerta no e-mail dela

LinkedIn, Indeed, Glassdoor, Catho, InfoJobs e Vagas.com mandam vaga nova por e-mail. É o caminho oficial, e resolve os sites que barram. Quem cria os alertas é ela, nas contas dela: um para cada nome de cargo, diário quando houver a opção (o LinkedIn aceita até 20). Você passa o endereço de cada site e, com o e-mail conectado por ela, só lê o que chegar.

### Porta 3: a página de carreiras das empresas

Pergunte por 10 a 20 empresas: onde ela já trabalhou, onde conhece alguém, as que ficam perto, as que admira. Ache a página de vagas de cada uma, na hora, e confira que ela abre e mostra as vagas: muita empresa usa a Gupy, o Vagas.com ou o portal do grupo a que pertence, e algumas só abrem no navegador. Diga à pessoa quais achou. Guarde o endereço de cada uma e olhe todo dia. Quando a mesma vaga estiver no site da empresa e em outro, o link que vale é o da empresa.

### A mais, conforme a pessoa

| Para quem | Onde |
|---|---|
| Vaga de entrada, sem faculdade | SINE da cidade e do estado. Várias prefeituras publicam a lista inteira, algumas com bairro, escolaridade e salário: busque "vagas SINE CIDADE" com a data da semana. O portal Emprega Brasil pede login do gov.br: ali só ela entra |
| Temporário e contratação rápida | Randstad, Adecco, Gi Group, ManpowerGroup, Luandre |
| Estágio e aprendiz | CIEE, Nube, 99jobs, Companhia de Estágios |
| Tecnologia | Programathor, GeekHunter, Coodesh e as vagas abertas em `github.com/backend-br/vagas` e `github.com/frontendbr/vagas` |
| Comunicação e design | Trampos |
| Remoto, inclusive de fora | Remotar. De fora, com o cargo em inglês e a lista pronta, sem login: `https://himalayas.app/jobs/api/search?q=NOME&country=BR` (já traz só o que aceita quem está no Brasil), `https://weworkremotely.com/remote-jobs.rss` e `https://remoteok.com/api` (nestes dois, confira se aceita gente do Brasil) |
| Pessoa com deficiência | "PCD" junto do nome do cargo, em todos os sites, e a Egalite |
| 50 anos ou mais | Maturi (ela se cadastra) |
| Gerência e direção | Michael Page, Robert Half |

### Site pago

Não indique. O texto da vaga abre de graça nos sites desta lista. Alguns cobram por destaque de currículo ou pelo direito de se candidatar a mais vagas. Se uma vaga boa só estiver num site pago, procure a mesma vaga na página da empresa.

## 3. Guardar

Na primeira vez, olhe 14 dias para trás. Depois, dois dias, para não perder o que entrou atrasado.

- **Repetida:** mesma empresa, mesma cidade e título parecido viram uma linha só, com todos os links.
- **Vencida ou fechada:** muda para encerrada.
- **Guarde o texto completo do anúncio.** A vaga sai do ar, e ele faz falta na entrevista.

Com as vagas guardadas, siga para a parte de escolher.

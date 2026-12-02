Desafio: Site Corporativo
Categoria: Web
Dificuldade: Média

🧠 Introdução
Nesta sala, o objetivo era identificar vulnerabilidades em uma máquina alvo e, por fim, obter acesso root. O desafio inicialmente parecia simples, mas exigiu uma enumeração cuidadosa e uma mudança de abordagem para descobrir o verdadeiro vetor de ataque.

Press enter or click to view image in full size

Comecei acessando o aplicativo web que estava rodando na porta 3000 , conforme indicado nas instruções da sala. À primeira vista, o site parecia completamente estático, sem campos de entrada óbvios ou comportamento dinâmico a ser explorado.

Para ampliar minha visibilidade, realizei uma varredura completa da rede usando o Nmap :

nmap -sS -sV -A -v <alvo> > nmap.txt
Essa varredura ajudou a identificar portas abertas, serviços em execução e possíveis pontos de entrada para testes adicionais.

Press enter or click to view image in full size

🌐 Análise de diretórios e subdomínios
Em seguida, tentei descobrir endpoints e subdomínios ocultos usando ferramentas comuns:

Gobuster
Amassar
Sublocalizador
Apesar de uma análise minuciosa por meio de fuzzing, nenhum diretório ou subdomínio útil foi identificado. Nesse ponto, as técnicas tradicionais de enumeração não estavam produzindo resultados.

⚙️ Identificando a pilha de tecnologias
Ao analisar mais detalhadamente a aplicação web, notei que ela havia sido construída usando Next.js. Esse foi um ponto de virada crucial, pois me permitiu focar nas vulnerabilidades específicas do framework.

Em seguida, executei uma varredura de vulnerabilidades usando o Nuclei :

núcleos -u http://<alvo>:3000//<target>:3000
Press enter or click to view image in full size

Durante a digitalização, um resultado se destacou:

CVE-2025–55182 — Potencial Execução Remota de Código (RCE)

Após pesquisar essa vulnerabilidade, descobri que ela poderia ser explorada por meio de uma solicitação POST manipulada com uma carga JSON maliciosa .

🎯 Explorando o RCE
Utilizando o Burp Suite , interceptei uma requisição e a modifiquei da seguinte forma:

Alterei o método HTTP para POST.
Injetou a carga útil JSON maliciosa no corpo da requisição.
Press enter or click to view image in full size

Após enviar a solicitação, consegui executar o código remotamente no alvo.

Receba as histórias de Day0x0f na sua caixa de entrada.
Cadastre-se gratuitamente no Medium para receber atualizações deste autor.

Digite seu e-mail
Inscreva-se

Lembre-se de mim para um login mais rápido

✅ Nesta etapa, consegui recuperar a flag inicial .

Press enter or click to view image in full size

🐚 Obtendo uma Concha Reversa
Para avançar para a fase de pós-exploração, estabeleci um shell reverso.

Primeiro, iniciei um ouvinte na minha máquina:

nc -lnvp 1337
Em seguida, executei um payload de shell reverso via RCE usando o Burp Suite. Isso me concedeu acesso interativo ao shell do sistema alvo.

Press enter or click to view image in full size

🔐 Escalada de Privilégios
Com o controle da máquina em mãos, comecei a enumerar os privilégios:

sudo -l
O resultado revelou que o usuário atual podia executar os seguintes comandos:

/usr/bin/python3
Com privilégios de sudo e sem necessidade de senha.

⚡ Explorando uma configuração incorreta do sudo
Essa configuração incorreta permitiu uma fácil escalada de privilégios. Eu executei:

sudo python3 -c 'import os; os.system("/bin/ash")'
Isso gerou um shell de root, dando-me controle total sobre o sistema.

Press enter or click to view image in full size

🏁 Capturando a Bandeira Final
Com o acesso root obtido, naveguei até:

/root/root.txt
e recuperou com sucesso a última bandeira .

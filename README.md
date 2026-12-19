# Simula-o-e-An-lise-de-Ransomware-e-Keylogger-com-Python
Projeto Prático: Simulação e Análise de Ransomware e Keylogger com Python
PS: o texto abaixo foi corrigido e adaptado com ajuda de IA.

1. Introdução

Durante este desafio, estudei o funcionamento de dois tipos de malware bastante conhecidos: Ransomware e Keylogger. O objetivo foi compreender como essas ameaças funcionam, quais recursos da linguagem Python podem ser utilizados em suas simulações e quais riscos representam para a segurança da informação.

Ao longo das aulas, tive contato com bibliotecas e conceitos de programação que permitem compreender melhor o funcionamento dessas ameaças, além de observar a importância das medidas de prevenção e proteção.

<img width="862" height="665" alt="image" src="https://github.com/user-attachments/assets/37ce858e-1c70-4530-b853-6520e19262bb" />
<img width="831" height="633" alt="image" src="https://github.com/user-attachments/assets/1a801938-2ef8-431c-b208-97af6f24c1f8" />
<img width="644" height="410" alt="image" src="https://github.com/user-attachments/assets/8238e2e9-3af7-4ba8-9168-709edbfe1d74" />
<img width="573" height="72" alt="image" src="https://github.com/user-attachments/assets/9fd9b903-da10-416b-808e-314ab35768fb" />


2. Ransomware

Aprendi que o Ransomware é um tipo de malware que utiliza criptografia para impedir o acesso da vítima aos próprios arquivos. Normalmente, os criminosos exigem um pagamento para fornecer uma possível forma de recuperação dos dados.

Na parte prática, estudei a utilização da biblioteca Fernet, disponível no pacote Cryptography do Python.

Com ela, compreendi conceitos importantes como:

Geração de chaves criptográficas.

Armazenamento e leitura de chaves em arquivos.

Criptografia de arquivos.

Descriptografia utilizando a chave correspondente.

Importância de manter cópias de segurança.

Também compreendi que a segurança da chave é fundamental, pois sua perda pode impossibilitar a recuperação dos arquivos criptografados.

3. Keylogger

O Keylogger é um tipo de malware que registra as teclas digitadas pelo usuário. Dependendo de sua implementação, pode representar um risco significativo, pois pode comprometer informações pessoais, credenciais e outros dados sensíveis.

Durante os estudos, conheci conceitos relacionados à captura de eventos do teclado, gravação de informações em arquivos e utilização de temporizadores com Python.

Também estudei o funcionamento da biblioteca Threading, especialmente a classe Timer, que permite executar uma função após determinado intervalo de tempo.

Essa parte do desafio me ajudou a compreender melhor o funcionamento de funções, parâmetros, bibliotecas e tratamento de erros em Python.

4. Medidas de prevenção e defesa

Após estudar o funcionamento dessas ameaças, compreendi a importância de adotar medidas de segurança para reduzir os riscos de infecção.

Entre as principais medidas estão:

Utilizar antivírus e manter suas definições atualizadas.

Manter o sistema operacional e os programas atualizados.

Evitar executar arquivos de origem desconhecida.

Utilizar senhas fortes e autenticação em dois fatores.

Realizar backups periódicos e manter cópias desconectadas do computador.

Utilizar firewall para controlar as conexões de rede.

Analisar arquivos suspeitos em ambientes isolados (Sandbox).

Evitar conceder permissões desnecessárias aos programas.

5. Conhecimentos adquiridos

Este desafio contribuiu para ampliar meus conhecimentos sobre Python e Segurança da Informação.

Consegui estudar conceitos de criptografia, manipulação de arquivos, bibliotecas externas, funções, importações, temporizadores e execução de tarefas.

Além da programação, compreendi melhor como determinadas ameaças podem comprometer a confidencialidade, a integridade e a disponibilidade das informações.

Outro aprendizado importante foi perceber que conhecer o funcionamento de um malware também é fundamental para desenvolver estratégias de detecção, prevenção e resposta a incidentes.

6. Conclusão

Concluo que este desafio foi importante para relacionar os conhecimentos de programação com situações reais da área de Segurança da Informação.

Mesmo sendo simulações educacionais, os exemplos demonstram como ferramentas relativamente simples podem ser utilizadas para executar ações prejudiciais quando empregadas de maneira maliciosa.

Meu principal aprendizado foi compreender que a Segurança da Informação não depende apenas de ferramentas de proteção, mas também do conhecimento técnico, da prevenção e da capacidade de identificar comportamentos suspeitos.

Pretendo continuar aprofundando meus conhecimentos em Python, análise de malware e segurança defensiva, buscando desenvolver habilidades práticas para atuar na área de Cibersegurança.




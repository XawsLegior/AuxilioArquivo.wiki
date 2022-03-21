## INSERT
`insert into(caminho) values(linha1/linha1, linha2)`
* caminho - Caminho completo de onde está o arquivo, ignorando a pasta path.
* linha1/linha1 - valores a serem inseridos na primeira linha, / é o separador. No arquivo é salvo valor/valor<br>
* Não mude a barra ou o programa para de funcionar, caso deseje realmente mudar esse valor altere também em comandos e tratamento, dentro de funcoes!
* ➥ ao usar , vai para próxima linha
* ➥ linha1/linha1, linha2

• Path: Database<br>
• Pasta: Servidor/Config
• Arquivo: exemplo.ini

• Vamos inserir o valor xaws na linha 1 e na linha 2 inserir Swax/123<br>
-- insert into(Servidor/Config/exemplo) values(xaws, swax/123)


## SELECT
`select posição from caminho where posição=valor`

• Vamos pegar o valor xaws independente de onde esteja no arquivo<br>
-- select 1 from Servidor/Config/exemplo where 1=xaws

• Vamos pegar o valor 123 da linha que começar com Swax<br>
-- select 2 from Servidor/Config/exemplo where 1=Swax


## UPDATE
`update posição from caminho/arquivo='novo valor' where posição=valor`

• Vamos mudar o nome xaws para legior <br>
-- update 1 from Servidor/Config/exemplo='legior' where 1=xaws

• Vamos mudar todos os valores da linha para desativado onde começar com o nome xaws <br>
-- update * from Servidor/Config/exemplo='desativado' where 1=xaws
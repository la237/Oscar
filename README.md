# Oscar
atividade do curso proa onde fomos propostos a fazer um banco de dados

/*exercicio 1*/
select count(*) from indicados_ao_oscar;

select distinct categoria 
from indicados_ao_oscar
order by categoria;

select count(distinct categoria) 
from indicados_ao_oscar;

select min(ano_cerimonia) 
from indicados_ao_oscar;

select max(ano_cerimonia) 
from indicados_ao_oscar;

select count(distinct edicao_cerimonia) 
from indicados_ao_oscar;

/*exercicio 2*/
select categoria, count(*) as total
from indicados_ao_oscar
group by categoria
order by total desc;

select categoria, count(*) as total
from indicados_ao_oscar
group by categoria
order by total desc
limit 1;

select categoria, count(*) as total
from indicados_ao_oscar
group by categoria
order by total asc
limit 1;

select max(ano_cerimonia)
from indicados_ao_oscar
where categoria = 'actress';

select distinct categoria
from indicados_ao_oscar
where ano_cerimonia = (
    select min(ano_cerimonia) from indicados_ao_oscar
)
and categoria not in (
    select distinct categoria
    from indicados_ao_oscar
    where ano_cerimonia = (
        select max(ano_cerimonia) from indicados_ao_oscar
    )
);

select distinct categoria
from indicados_ao_oscar
where categoria like '%directing%';

/*exercicio 3*/
select count(*) 
from indicados_ao_oscar
where nome_indicado like '%natalie portman%';

select count(*) 
from indicados_ao_oscar
where nome_indicado like '%natalie portman%'
and vencedor = 1;

select ano_cerimonia, nome_filme
from indicados_ao_oscar
where nome_indicado like '%natalie portman%';

select ano_cerimonia, categoria, nome_filme, vencedor
from indicados_ao_oscar
where nome_indicado like '%natalie portman%';

select count(*) 
from indicados_ao_oscar
where nome_indicado like '%amy adams%'
and vencedor = 1;

select count(*) 
from indicados_ao_oscar
where nome_indicado like '%amy adams%'
and vencedor = 0;


select count(*) 
from indicados_ao_oscar
where nome_indicado like '%denzel washington%'
and vencedor = 1;

select count(*) 
from indicados_ao_oscar
where nome_indicado like '%denzel washington%';

select ano_cerimonia, categoria, nome_filme
from indicados_ao_oscar
where nome_indicado like '%denzel washington%'
and vencedor = 1;

/*exercicio 4*/
select nome_indicado, ano_cerimonia, nome_filme
from indicados_ao_oscar
where categoria = 'actress'
and vencedor = 1
order by ano_cerimonia asc
limit 1;

select nome_indicado, ano_cerimonia, nome_filme
from indicados_ao_oscar
where categoria = 'actor'
and vencedor = 1
order by ano_cerimonia asc
limit 1;

select count(*) 
from indicados_ao_oscar
where vencedor = 1;

select nome_filme
from indicados_ao_oscar
where categoria in ('best motion picture', 'outstanding picture')
and vencedor = 1;

select count(distinct nome_filme)
from indicados_ao_oscar
where categoria in ('best motion picture', 'outstanding picture')
and vencedor = 1;

/*EXERCICIO 5*/
select nome_indicado, count(*) as total
from indicados_ao_oscar
group by nome_indicado
having count(*) > 1
order by total desc;

select nome_indicado, count(*) as total
from indicados_ao_oscar
group by nome_indicado
order by total desc
limit 1;

select nome_indicado, count(*) as total
from indicados_ao_oscar
group by nome_indicado
having count(*) > 3 
and sum(vencedor) = 0;

select nome_indicado
from indicados_ao_oscar
group by nome_indicado
having count(distinct categoria) > 1;

select count(*)
from (
    select nome_indicado
    from indicados_ao_oscar
    group by nome_indicado
    having count(*) = 1
) as sub;

select ano_cerimonia, count(*) as total
from indicados_ao_oscar
group by ano_cerimonia
order by total desc
limit 1;

/*EXERCICIO 6*/
select ano_cerimonia
from indicados_ao_oscar
where lower(nome_filme) like '%toy story%'
and vencedor = 1;

select count(*)
from indicados_ao_oscar
where lower(nome_filme) like '%toy story%';

select distinct categoria
from indicados_ao_oscar
where lower(nome_filme) like '%toy story%';

select edicao_cerimonia
from indicados_ao_oscar
where lower(nome_filme) like '%crash%';

select count(*)
from indicados_ao_oscar
where lower(nome_filme) like '%crash%';

select *
from indicados_ao_oscar
where lower(nome_filme) like '%crash%'
and lower(categoria) like '%picture%'
and vencedor = 1;

select *
from indicados_ao_oscar
where lower(nome_filme) like '%central do brasil%';


select count(*)
from indicados_ao_oscar
where lower(nome_filme) like '%central do brasil%';

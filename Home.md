9 AĞUSTOS 2023
PL/SQL konusuna küçük bir giriş yaptım. Bazı komutları ve bunların nasıl çalıştırılacağını öğrendim.

İnsert etmek için gerekli kod bloğu örneği:

insert into TSTAYJYER_MANAGERS (MANAGER_ID, MANAGER_NAME)
values (1,'tahir')

Update etmek için kod örneği:

update TSTAJYER_MANAGERS a
set a.MANAGER_NAME = 'BARIS'
where a.MANAGER_ID = '1'

delete etmek için kod örneği:
delete from TSTAJYER MANAGERS
WHERE MANAGER_NAME = 'TAHA'



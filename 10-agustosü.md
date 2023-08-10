10 Ağustos
PL/SQL sytanxına küçük bir giriş yaptım

Bu kodlar genel olarak 3 sectiondan oluşur. Diğer kodlar ile içiçe çalışabilmesi için begin ve end kullanılır.

Declaration section için bir kod örneği:

//
DECLARE 
   message  varchar2(20):= 'Hello, World!'; 
BEGIN 
   dbms_output.put_line(message); 
END;
//
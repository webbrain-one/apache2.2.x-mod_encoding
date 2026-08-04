# apache2.2.x-mod_encoding

¿Cómo compilar mod_encoding de apache2.2.x? Aquí está.

## Descargar los archivos originales

	mod_encoding-20021209.tar.gz
	mod_encoding.c.apache2.20040616
	mod_encoding.c-apache2.2-20060520.patch

## Descomprimir & Reemplazar & Parchear

* Descomprimir:

		$ tar -xzf mod_encoding-20021209.tar.gz

* Reemplazar con el archivo .c para apache2.2.x (en lugar del antiguo archivo para apache1.3):

		$ cd mod_encoding-20021209
		$ cp ../mod_encoding.c.apache2.20040616 mod_encoding.c

* Parchear:

		$ patch -p0 < ../mod_encoding.c-apache2.2-20060520.patch


## Compilar & Instalar **mod_encoding**

* Compilar **iconv-hook**

		$ cd lib
		$ ./configure --prefix=/usr
		$ make

* Instalar la herramienta **apxs** para compilar módulos de apache:

		$ yum install httpd-devel.x86_64

Luego, obtenemos apxs en：/usr/sbin/apxs

* Compilar & instalar **mod_encoding.so**

		$ ./configure --with-apxs=/usr/sbin/apxs --with-iconv-hook=/usr/include
		$ make
		$ gcc -shared -o mod_encoding.so mod_encoding.o -Wc,-Wall -Llib -liconv_hook
		$ cp mod_encoding.so /etc/httpd/modules/

## Configurar & Reiniciar apache2.2.x

* Buscar las líneas en el archivo **httpd.conf** para cargar módulos de apache, agregar una línea:

		LoadModule encoding_module modules/mod_encoding.so

* Dentro de la directiva **VirtualHost** correcta de ese archivo, agregar líneas: 

		<IfModule mod_encoding.c>
			EncodingEngine on
			NormalizeUsername on
			SetServerEncoding GBK
			DefaultClientEncoding UTF-8 GBK GB2312
		</IfModule>

* Reiniciar apache

		sudo service httpd stop
		sudo service httpd start

## Obras destacadas de los autores originales

> http://webdav.todo.gr.jp/download/mod_encoding-20021209.tar.gz
> http://webdav.todo.gr.jp/download/experimental/mod_encoding.c.apache2.20040616
> http://www.aconus.com/~oyaji/faq/mod_encoding.c-apache2.2-20060520.patch

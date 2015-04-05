Creacion de Tema

Empezamos creando un módulo mediante comando. Abriremos la consola de comandos de windows y nos colocaremos en la carpeta donde tenemos instalado odoo. A continuación escribiremos:
runtime/python/python-oe.exe source/odoo.py scaffold -t theme "Dummy Theme" source/addons
Iniciamos odoo, buscamos e instalamos el tema.
Una vez creado, iremos a la carpeta del módulo y editaremos el archivo pages.xml añadiendo:
<OpenERP> 
    <data> 
<template id="website.hello" name="Homepage" page="True">
    <t t-call="website.layout">
        <div id="wrap" class="oe_structure oe_empty">
        </div>
    </t>
</template>
</ data> 
</ OpenERP>
Abrimos el archivo _openerp_.py y comentamos las lineas referentes a options y a snippets.
Reiniciamos odoo y actualizamos el tema. Lo podemos visualizar en la página http://localhost:8069/page/hello 
Para añadir tu contenido editaremos el anterior archivo añadiendo:
<section>
      <div class="container">
        <div class="row">
           <h1>This is Your Content</h1>
              <p>Isn't amazing to edit everything inline?</p>
           <hr/>
        </div>
      </div>
 </section>
Para añadir un menu añadiremos:
<record id="hello_menu" model="website.menu">
    <field name="name">Hello</field>
    <field name="url">/page/hello</field>
    <field name="parent_id" ref="website.main_menu"/>
    <field name="sequence" type="int">20</field>
</record>
Para añadirle estilo deberemos entrar en la carpeta static/style y crear un archivo custom.less:
h1 {
    color: #215487;
}
span {
    border: 2px solid black;
    background-color: #eee;
}
pasarlo a custom.css mediante un compilador y añadir en el archivo pages.xml:
<template id="dummy_theme_asset" name="website assete for Dummy theme" inherit_id="website.theme">
    <xpath expr="." position="inside">
        <link rel="stylesheet" href="/dummy_theme/static/style/custom.css"/>
    </xpath>
</template>
 Para añadir un layout mediante bootstrap editar el archivo page.xml añadiendo:
<section>
    <div class="container">
        <div class="row">
            <div class="alert alert-primary" role="alert">
                <a href="#" class="alert-link">...</a>
            </div>
            <div class="col-md-6 bg-blue">
                <h2>BLUE it!</h2>
            </div>
            <div class="col-md-6 bg-green">
                <h2>GREEN THAT!</h2>
            </div>
        </div>
    </div>
</section>
para añadirle un stilo al layout abrir el archivo custom.less añadiendo:
@brand-primary: #1abc9c;
@color-blue: #3498db;
@color-green: #2ecc71;

.bg-blue { background: @color-blue; }
.bg-green { background: @color-green; }

.h2 { color: white; }
y compilarlo a css de nuevo.


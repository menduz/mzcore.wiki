# Clases
## Creación de clases:
`(function(){
    function MiClase(){
        //Métodos y propiedades estáticas PRIVADAS, declaradas con var
        var contadorInstancias = 0;
        var instancias = [];
        var agregarInstancia = function(instancia){
                contadorInstancias++;
                console.log("Instancias " + contadorInstancias);
                instancias.push(instancia);
        }


        //Propiedades. Declararlas
        this.Nombre = null;

        //Constructor
        this.init = function(arg1, arg2){
                this.Nombre = arg1;
                console.log("Constructor MiClase");
                agregarInstancia(this);
                return this;
        }

        //Metodos y propiedades publicas
        this.show = function(){
            console.log(this.Nombre);
        }

        return this;
    }
    mz.ext("MiClase",MiClase);

    var miClase = new mz.MiClase("hola mundo");
    miClase.show();

    function MiClaseHija(){
        //Métodos y propiedades estáticas PRIVADAS, declaradas con var
        var OtroPrivadoDeLaHija = false;

        //Constructor
        this.init = function(arg1, arg2){
            this._super(arg1,arg2);
            this.Nombre = this.Nombre + "!!!";
        }

        //Metodos y propiedades publicas
        this.show = function(){
            console.log("¡¡¡" + this.Nombre);
            this._super(); // llama a show de la clase padre
        }

        return this;
    }

    mz.ext("ClaseHija",mz.MiClase,MiClaseHija);

    var hija = new mz.ClaseHija("Hola mundo");
    hija.show();
})();`

`
  public static void main(String[] args) {
        //en el metodo main los constructores ya se usan ejem;"5"
        
        Test1 objeto1=new Test1(5);
        //   REFERENCIA  | INSTANCIA CON LA PALABRA #NEW" ES UN CONNSTRUCTOR 
        Test1 objeto2=new Test1();
        
        
        JFrame ventana=new JFrame("mi primer ve ntanita");   //crear una ventana visual "JFrame"
        ventana.setSize(400, 400);            //tamaño de la ventana
        ventana.setVisible(true);
        
        
    }
    
}

`
# ejercicios de contructores tipo examen               //este codigo no tiene error   

publuc Test1{
   public Test1(){  }
   public void Test1{  }                  //esté un metodo por la palabra "void" xq es un tipo de retorno

# ejercicio tipo examen 2
public clas Test1{
int x;
float y;
public Test1 (int x, float y) {  }
public Test1 (float x, int y) {  }
public Test1 (int y, float x) {  }   //esta linea tiene error xq se repiten los valores con la primer linea



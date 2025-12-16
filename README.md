# Hackerrank-3
La plataforma te dará pistas si tu solución tiene errores en la sintaxis. Si tienes problemas para entender las instrucciones puedes pedir ayuda a tu instructor.

Solucion Codigo: 
import java.io.*;
import java.math.*;
import java.security.*;
import java.text.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.regex.*;

class Result {

    /*
     * Complete the 'plusMinus' function below.
     *
     * The function accepts INTEGER_ARRAY arr as parameter.
     */

    public static void plusMinus(List<Integer> arr) {
    // Write your code here
            int positivos = 0;
            int negativos = 0;
            int ceros = 0;
            
            for (int num : arr) {
            if (num > 0) {
                positivos++;
            } else if (num < 0) {
                negativos++;
            } else {
                ceros++;
            }
        }

        int n = arr.size();

        double propPos = (double) positivos / n;
        double propNeg = (double) negativos / n;
        double propCero = (double) ceros / n;

        //  decimales
        System.out.printf("%.6f%n", propPos);
        System.out.printf("%.6f%n", propNeg);
        System.out.printf("%.6f%n", propCero);
    }
}



public class Solution {
    public static void main(String[] args) throws IOException {
        BufferedReader bufferedReader = new BufferedReader(new InputStreamReader(System.in));

        int n = Integer.parseInt(bufferedReader.readLine().trim());

        String[] arrTemp = bufferedReader.readLine().replaceAll("\\s+$", "").split(" ");

        List<Integer> arr = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            int arrItem = Integer.parseInt(arrTemp[i]);
            arr.add(arrItem);
        }

        Result.plusMinus(arr);

        bufferedReader.close();
    }
}

Solucion pantallazao:
![alt text](image.png)

![alt text](image-1.png)
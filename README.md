EX1:
import java.util.Scanner;

public class EX1 {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int[] vetor = new int[5];

        for (int i = 0; i < 5; i++) {
            System.out.print("digite um numero: ");
            vetor[i] = sc.nextInt();
        }

        System.out.println("numeros digitados: ");
        for (int i = 0; i < 5; i++) {
            System.out.println(vetor[i]);
        }
    }
}



nota:
import java.util.Scanner;

public class NotasAlunos {
    public static void main(String[] args) {

        Scanner ler = new Scanner(System.in);
        double[][] notas = new double[10][4];

        double soma = 0;
        double maior = Double.MIN_VALUE;
        double menor = Double.MAX_VALUE;

        // Ler as notas
        for (int i = 0; i < 10; i++) {
            System.out.println("Aluno " + (i + 1));

            for (int j = 0; j < 4; j++) {
                System.out.print("Digite a nota " + (j + 1) + ": ");
                notas[i][j] = ler.nextDouble();

                soma += notas[i][j];

                if (notas[i][j] > maior) {
                    maior = notas[i][j];
                }

                if (notas[i][j] < menor) {
                    menor = notas[i][j];
                }
            }
        }

        double media = soma / 40;

        System.out.println("\nMédia das notas: " + media);
        System.out.println("Maior nota: " + maior);
        System.out.println("Menor nota: " + menor);

        ler.close();
    }
}



consoantes:
import java.util.Scanner;

public class Consoantes {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("digite uma frase: ");
        String frase = sc.nextLine().toLowerCase();

        int contador = 0;

        System.out.print("consoantes encontradas: ");

        for (int i = 0; i < frase.length(); i++) {
            char c = frase.charAt(i);

            if (Character.isLetter(c) && "aeiou".indexOf(c) == -1) {
                System.out.println(c);
                contador++;
            }
        }

        System.out.println("Quantidade de consoantes: " + contador);
    }
}



Alunos:
import java.util.Scanner;

public class Alunos {
    public static void main(String[] args) {

        Scanner ler = new Scanner(System.in);
        double[][] notas = new double[10][4];

        double soma = 0;
        double maior = Double.MIN_VALUE;
        double menor = Double.MAX_VALUE;

        // Ler as notas
        for (int i = 0; i < 10; i++) {
            System.out.println("Aluno " + (i + 1));

            for (int j = 0; j < 4; j++) {
                System.out.print("Digite a nota " + (j + 1) + ": ");
                notas[i][j] = ler.nextDouble();

                soma += notas[i][j];

                if (notas[i][j] > maior) {
                    maior = notas[i][j];
                }

                if (notas[i][j] < menor) {
                    menor = notas[i][j];
                }
            }
        }

        double media = soma / 40;

        System.out.println("\nMédia das notas: " + media);
        System.out.println("Maior nota: " + maior);
        System.out.println("Menor nota: " + menor);

        ler.close();
    }
}



vetores:
import java.util.Scanner;
import java.util.Arrays;

public class Vetores {
    public static void main(String[] args) {

        Scanner ler = new Scanner(System.in);

        int[] A = new int[10];
        int[] B = new int[20];
        int[] C = new int[30];

        // Ler vetor A
        System.out.println("Digite 10 números para o vetor A:");
        for (int i = 0; i < A.length; i++) {
            A[i] = ler.nextInt();
        }

        // Ler vetor B
        System.out.println("Digite 20 números para o vetor B:");
        for (int i = 0; i < B.length; i++) {
            B[i] = ler.nextInt();
        }

        // Juntar A e B no vetor C
        for (int i = 0; i < A.length; i++) {
            C[i] = A[i];
        }

        for (int i = 0; i < B.length; i++) {
            C[i + 10] = B[i];
        }

        // Ordenar vetor C
        Arrays.sort(C);

        // Mostrar vetor C ordenado
        System.out.println("Vetor C ordenado:");
        for (int i = 0; i < C.length; i++) {
            System.out.print(C[i] + " ");
        }

        ler.close();
    }
}

import java.util.*;

import org.w3c.dom.stylesheets.MediaList;
public class Vetor {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		Scanner leia = new Scanner(System.in);
		
		//Declaração de variáveis
		int	nota1,
			nota2,
			nota3;
		
		int notas[] = new int[3];
		
		System.out.println("Teste");
		nota1 = 7;
		notas[0] = 7;
		
		System.out.print("Digite a primeira nota: ");
		nota2 = leia.nextInt();
		
		System.out.print("Digite a segunda nota no vetor: ");
		notas[1] = leia.nextInt();
		
		for(int i = 0; i < 3; i++){
			System.out.print("Digite a " + (i+1) + "ª nota no vetor: ");
			notas[i] = leia.nextInt();
		}
		
		System.out.println(nota1);
		System.out.println(notas[3]);
		
		
		
		
		
		
		
		
		float	mediaFinal;
		
		//Primeira nota
		do{
			System.out.println("Primeira nota: ");
			nota1 = leia.nextInt();
			
			if (nota1 < 0 || nota1 > 100) {
				System.out.println("Inválido.");
			}
		}while (nota1 < 0 || nota1 > 100);
		
		//Segunda nota
		do{
			System.out.println("Segunda nota: ");
			nota2 = leia.nextInt();
			
			if (nota2 < 0 || nota2 > 100) {
				System.out.println("Inválido.");
			}
		}while (nota2 < 0 || nota2 > 100);
		
		//Terceira nota
		do{
			System.out.println("Terceira nota: ");
			nota3 = leia.nextInt();
			
			if (nota3 < 0 || nota3 > 100) {
				System.out.println("Inválido.");
			}
		}while (nota3 < 0 || nota3 > 100);
		
		mediaFinal = (nota1 + nota2 + nota3) / 3;
		
		System.out.println(nota1);
		System.out.println(nota2);
		System.out.println(nota3);
		System.out.println(mediaFinal);
	}

}

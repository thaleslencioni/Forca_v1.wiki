import random

palavra = ''
pal_escondida = []
letter = []
errors = []
usuario = ''
tabuleiro = ['''

------------Jogo da Forca ------------

+---+
|   |
    |
    |
    |
    |
========== ''', '''

------------Jogo da Forca ------------

+---+
|   |
0   |
    |
    |
    |
========== ''','''

------------Jogo da Forca ------------

+---+
|   |
0   |
|   |
    |
    |
========== ''','''

------------Jogo da Forca ------------

 +---+
 |   |
 0   |
/|   |
     |
     |
========== ''','''

------------Jogo da Forca ------------

 +---+
 |   |
 0   |
/|\  |
     |
     |
========== ''','''

------------Jogo da Forca ------------

 +---+
 |   |
 0   |
/|\  |
 |   |
     |
========== ''','''

------------Jogo da Forca ------------

 +---+
 |   |
 0   |
/|\  |
 |   |
/    |
========== ''','''

------------Jogo da Forca ------------

 +---+
 |   |
 0   |
/|\  |
 |   |
/ \  |
========== ''']

class Hangman:

    
    def __init__(self, palavra):
        status = 0
        print(tabuleiro[status])
        #print(palavra)
        
    def guess(self, letter):
        
        global palavra
        global tam_word
        global pal_escondida
        
        print('\nO tamanha da palavra é de: %a letras\n' %(tam_word))

        global status
        global c_word
        n = 0
        letra = ''
        
        while status < 7:
            
            if c_word == tam_word:
                
                return True
                    
            #Pede uma letra na tela do usuario
            letra = str(input('\nDigite uma letra: \n'))
            
            if len(letra) > 1 or len(letra) == 0:
                
                print('\nVoce digitou duas ou mais letras, ou nao digitou nada. Digite uma letra apenas!\n')
                
            elif letra in letter:
                
                print('\nLetra repetida! Digite outra!\n')
            
            else:
                
                if letra in palavra:

                    print('\n Parabens, voce acertou!!\n')
                    
                    f = palavra.count(letra)
                    #print('f é: %a' %(f))
                    if f > 1:
    
                        p = palavra.index(letra)
                        #print('p1 é: %a' %(p))  
                        pal_escondida.pop(p)
                        #print(pal_escondida)
                        pal_escondida.insert(p,letra)
                        
    
                        p = palavra.index(letra, p+1)
                        #print('p2 é: %a' %(p)) 
                        pal_escondida.pop(p)
                        #print(pal_escondida)
                        pal_escondida.insert(p,letra)
                        
                    
                    else:

                        p = palavra.index(letra)
                        pal_escondida.pop(p)
                        #print(pal_escondida)
                        pal_escondida.insert(p,letra)
                        
                        
                    c_word += f
                    #print('\nAs letras corretas estao em: %a ' %(c_word))
                    
                    #Adiciona a letra na lista letter de palavras corretas e imprime na tela
                    letter.append(letra)
                
                        
                else:
        
                    
                    #Envia uma mensagem ao usuario
                    print('\n Voce errou, tente novamente!\n ')
                    
                    #Faz a conta da var status para aumentar o erro
                    status += 1
                    
                    
                    #Adiciona a letra na lista errors de palavras erradas e imprime na tela
                    errors.append(letra)
                
                n += 1
                
                #Imprime o tabuleiro na tela do usuario mostrando o status
                print(tabuleiro[status])
                    
                #Imprime a lista pal_escondida
                print(pal_escondida)
                
                print('\nAs letras corretas ate agora sao:\n %a\n' %(letter))
                print('\nAs letras incorretas ate agora sao:\n %a\n' %(errors))
                
    def hide_word(self):
        
        global tam_word
        i = 0
        global pal_escondida
        
        while i < tam_word:
            
            pal_escondida.append('-')
            i += 1
            
        print(pal_escondida)    

    def hangman_over(self):
        
        global status
        
        if status == 7:
            
            print('\nAcabou o jogo, voce foi enforcado!\n')
                
    def hangman_won(self):
        
        global c_word
        
        if c_word == tam_word:
            
            print('\nParabens voce ganhou o jogo!\n')
                        
        
    #def print_game_status(self):
        
           
    
#Funcao para ler a palavra no arquivo
def random_word():
    with open('palavras.txt', 'rt') as f:

        bank = f.readlines()
        
    return bank[random.randint(0,len(bank)-1)].strip()

# Recebe o tamanho da palavra
palavra = random_word()
tam_word = len(palavra)

# Abre a funcao random_word para escolher a palavra
#palavra = random_word()


# Imprime o tabuleiro inicial na tela do usuario
status = 0

# Contador de tentativas
#print('\nVoce tem 7 tentativas! Vamos comecar!\n')

# Pede o nome do usuario
usuario = str(input('\nQual o seu nome: \n'))
print('\nBem vindo ao jogo da Forca %a, voce vai se divertir!! \n\nVoce tem 7 tentativas! Vamos comecar!\n' %(usuario))


# Variavel para verificar se acertou a palavra
c_word = 0

def main():
    
    global palavra
    
    game = Hangman(palavra)
    
    game.hide_word()
    
    game.guess(letter)
    
    #game.print_game_status()
    
    game.hangman_over()
    
    game.hangman_won()
    
if __name__ == '__main__':
    main()

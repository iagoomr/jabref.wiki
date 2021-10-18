## Jabref Test coverage
Cobertura de teste feita na classe equals, usando o método public static boolean 

## Tabela múltiplas condições
| D     | Condição     | Situação pra True     | Situação pra False     |
|---    |---    |---    |---    |
| 43     | this == o     | this == o     |  this != o     |
| 46     | o == null     | o != null     | o == null     |
| 46    | getClass() != o.getClass()     | getClass() != o.getClass()     | getClass() == o.getClass()     |


## Código dos testes realizados:

```
package org.jabref.logic.integrity;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class IntegrityMessageTest {
    private IntegrityMessage imsg;

    @BeforeEach
    public void setup(){
        imsg = new IntegrityMessage(null,null,null);

    }

    @Test
    public void testEqualsF(){
        boolean Retorno = imsg.equals(imsg);
        assertEquals(true, Retorno);
    }

    @Test
    public void testEquals(){
        boolean Retorno = imsg.equals(null);
        assertEquals(false,Retorno);
    }
}

```
# Envio de emails

O envio de e-mails da aplicação está inicialmente configurado para ocorrer via protocolo SMTP, utilizando uma conta gmail criada para funcionar de forma exclusiva. 

O intuíto dessa documentação é demonstrar como enviar emails com o utilitário desenvolvido, de modo que os detalhes de implementação não serão abordados.

A ideia de estruturação é desacoplar a responsabilidade de configurar o payload de email das classes de serviço, assim a implementação de exemplo faz uso do padrão observer.

## Exemplificação de uso
***

- Na classe DummyController, é feito o disparo de um evento do tipo _DummyEvent_ por intermédio do _ApplicationEventPublisher_, que é uma interface própria do Spring cujo o intuito é a publicação de eventos:

```java
public class DummyController {

    private final ApplicationEventPublisher applicationEventPublisher;
    
    @GetMapping("/email")
    public ResponseEntity<?> sendEMail(@RequestParam String name, @RequestParam String toEmail) {
        applicationEventPublisher.publishEvent(new DummyEvent(name, toEmail));
        return ResponseEntity.ok().build();
    }
}
```

- O evento _DummyEvent_ é definido dentro do pacote _event_ e deve conter os campos que são importantes para a notificação:

```java
@Getter
@AllArgsConstructor
public class DummyEvent {
    private final String name;
    private final String toEmail;
        
}
```
- O evento lançado é então capturado pelo _listener_ do evento, que precisa ser marcado com a anotação _@EventListener_ para escutar por eventos, _@Component_ para ser mapeado como um _Bean_ e adicionalmente pode ser anotado com _@Async_ para que seu processamento ocorra de forma assíncrona:

```java
@AllArgsConstructor
@Component
public class DummyListener {
    private final AsyncMessageService<Email> asyncMessageService;
    private final EmailProperties emailProperties;

    @EventListener
    @Async
    public void onDummyEvent(DummyEvent dummyEvent) {
        String name = dummyEvent.getName();
        String to = dummyEvent.getToEmail();

        Map<String, Object> context = Map.of("name", name);
        Email email = Email.builder()
            .subject("testEmail")
            .variables(context)
            .to(to)
            .from(emailProperties.getUsername())
            .templateName(TemplateType.REGISTRATION_PRODUTOR)
            .build(); 
                     
            asyncMessageService.sendMessage(email);
            
    }
    
}

```

Assim, há a injeção do _AsyncMessageService_ que é um serviço genérico para envio de notificações e que possui a implementação para envio de emails na classe _EmailService_.

A variável _context_ é um mapa que armazena as variáveis que serão injetadas no template _html_ por intermédio do _Thymeleaf_, conforme detalhado adiante.

O atributo _templateName_ representa o template _.html_ que será usado e a cada novo template deve ser criado um enum para evitar que seja _hard-coded_.

O atributo _from_ representa o _email_ do remetente, também deve ser usado a partir de uma classe de constantes ou configuração.

- O corpo do email é um arquivo _html_ com mecanismo de template definido pelo _Thymeleaf_, de modo que sua criação deve ser em 
_Muda/backend/agricultura-familiar/src/main/resources/templates/_ para que seja automaticamente detectado sem nenhuma configuração adicional, assim um arquivo de exemplo é definido da seguinte maneira:

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

</head>

<body style="margin: 0; padding: 0; font-family: sans-serif; color: #262626;">
    <h3>Olá <span th:text="${name}" />, tudo bem?</h3>
    <br>
    <p>Recebemos seu de cadastro! Confiramos que seu registro foi bem sucedido</p>
    <br>
    <h4>Abraços,</h4>
    <h4>Equipe Muda</h4>
</body>

</html>
```

Em que _${name}_ será injetado a partir do mapa _context_ definido no exemplo na classe _DummyListener_.

## Observações importantes

As credenciais do email são capturadas via variáveis de ambiente e definidas no arquivo _application.properties_:
```yaml
spring.mail.username=${MUDA_EMAIL_USERNAME}
spring.mail.password=${MUDA_EMAIL_PASSWORD}
```
Assim, é recomendado que se configure variáveis ambiente para a aplicação das credenciais. Alternativamente pode-se substituir diretamente no código, porém as credenciais não devem ser submetidas ao repositório sob nenhuma hipótese.


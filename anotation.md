struct pollfd {
    int   fd;         // 1. O número do File Descriptor (o socket)
    short events;     // 2. O que você QUER que aconteça (Input)
    short revents;    // 3. O que REALMENTE aconteceu (Output)
};


fd
É o identificador do socket.

Se for o seu socket mestre, você coloca o server_fd.

Se for um cliente que acabou de conectar, você coloca o client_fd.

Dica: Se você colocar um valor negativo no fd, o poll() ignora essa estrutura (útil para "desativar" um usuário temporariamente sem remover ele do array).




events (Bitmask de pedidos)
Aqui você usa as "flags" para dizer o que te interessa. No IRC, você usará quase sempre:

POLLIN: "Me avise se chegar dado novo (ou nova conexão)".

POLLOUT: "Me avise se eu já posso enviar dados sem bloquear".



revents (Returned Events)
Este é o campo que o Kernel preenche para você. Você nunca escreve nele.
Quando o poll() retorna, você faz um if para checar esse campo:

if (pfd.revents & POLLIN): "Opa, chegou algo!"

if (pfd.revents & POLLHUP): "O cliente desconectou bruscamente (Hang up)".

if (pfd.revents & POLLERR): "Deu erro no socket".


----------------------------------------


A "Falsa Promessa" do poll()
O poll() te avisa: "Ei, tem dados para ler no FD 5!". Mas, entre o momento em que o poll() retorna e o momento em que você chama o recv(), o pacote pode ser descartado por um erro de soma (checksum) ou o cliente pode ter enviado um comando RST (reset) para cancelar a conexão.

No modo Blocking: Se o dado sumiu, o recv() vai ficar parado esperando um dado que nunca chegará. Como seu servidor é uma única thread, ninguém mais no IRC consegue falar. O servidor "congelou".

No modo Non-blocking: O recv() tenta ler, vê que não tem nada e retorna imediatamente um erro chamado EAGAIN ou EWOULDBLOCK. Seu servidor segue em frente para o próximo cliente.

2. O Problema das Mensagens Incompletas
O protocolo TCP é um stream de bytes, não um stream de mensagens.
Se um usuário enviar uma mensagem gigante, o poll() vai disparar POLLIN. Se você chamar recv() e pedir 1024 bytes, mas só chegaram 500:

Blocking: O recv() vai travar o servidor inteiro esperando os outros 524 bytes chegarem.

Non-blocking: O recv() te entrega os 500 bytes que já estão no buffer e retorna. Você guarda esses 500 bytes num "buffer temporário" daquele cliente e volta para o poll() para atender outros usuários enquanto o resto da mensagem não chega.
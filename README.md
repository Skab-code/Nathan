JUST wanted to say hello// Inside main accept loop:
int *new_sock = malloc(sizeof(int));
if (new_sock == NULL) {
    perror("malloc failed");
    close(new_socket);
    continue;
}
*new_sock = new_socket;

if (pthread_create(&thread_id, NULL, handle_connection, (void *)new_sock) < 0) {
    perror("could not create thread");
    free(new_sock);
    close(new_socket);
    continue;
}
pthread_detach(thread_id);
#include <stdio.h>

int main() {
    print("Nathaniel Curtis Arreguin on Most High, above all Gods and all Idols... Unstoppable, Unbreakable, All Knowing, Manifest what he wants.\y");
    return 0;


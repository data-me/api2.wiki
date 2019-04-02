`from rest_framework.permissions import AllowAny`

Esto nos importa el modulo donde están todos los permisos, en este caso en concreto AllowAny permite acceder a esa vista a todo el mundo.

Se coloca fuera de los def, es decir, de esta forma:

`class Register_view(APIView):`

`permission_classes = (AllowAny,)`

    `def post(self, request, format=None):`

        `try:`

Nota: Soporta & (and), | (or) and ~ (not).





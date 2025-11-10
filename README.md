```bash
npm install js-cookie
npm install -D @types/js-cookie
```

-----

### Fase 1: Creación y Configuración

#### `src/app/globals.css`

Limpia este archivo y añade las directivas base de Tailwind:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

#### `.env.local`

Crea este archivo en la raíz de tu proyecto. (Recuerda que la URL real debes obtenerla en clase).

```
NEXT_PUBLIC_API_URL=http://tu-api-aqui.com/api
```

-----

### Fase 2: Configuración de la API y Autenticación

Primero, definamos los tipos de datos que usaremos.

#### `src/lib/types.ts`

```typescript
// Define las estructuras de datos que tu API devuelve.
// Ajústalos según la respuesta real de tu API.

export interface User {
  id: string;
  name: string;
  username: string; // ej: @asmith
  avatarUrl?: string; // URL a una imagen de avatar
}

export interface Post {
  id: string;
  content: string;
  createdAt: string;
  author: User;
  commentCount: number; [cite_start]// El PDF muestra "2 comentarios" [cite: 38]
}

export interface Comment {
  id: string;
  content: string;
  createdAt: string;
  author: User;
}

export interface AuthResponse {
  token: string;
  user: User;
}
```

#### `src/context/AuthContext.tsx`

Este es el núcleo de la sesión de usuario. Usará `localStorage` para persistir la sesión en el cliente y `js-cookie` para que el middleware pueda verificarla.

```tsx
'use client';

import React, { createContext, useContext, useState, useEffect, ReactNode } from 'react';
import { useRouter } from 'next/navigation';
import { User, AuthResponse } from '@/lib/types';
import Cookie from 'js-cookie';

// Define la URL de la API
const API_URL = process.env.NEXT_PUBLIC_API_URL;

interface AuthContextType {
  user: User | null;
  token: string | null;
  loading: boolean;
  login: (username: string, password: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export const AuthProvider = ({ children }: { children: ReactNode }) => {
  const [user, setUser] = useState<User | null>(null);
  const [token, setToken] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);
  const router = useRouter();

  useEffect(() => {
    // Al cargar la app, revisa si hay un token en las cookies
    const tokenFromCookie = Cookie.get('auth-token');
    if (tokenFromCookie) {
      // Aquí deberías verificar el token contra tu API (ej: un endpoint /me)
      // Por simplicidad, si hay token, asumimos que es válido
      // En un caso real, harías un fetch a /me para obtener los datos del usuario
      // y guardarlos con setUser.
      // Por ahora, solo guardamos el token.
      setToken(tokenFromCookie);
      
      // Simulación: Cargamos el usuario de localStorage si existe
      const storedUser = localStorage.getItem('user');
      if (storedUser) {
        setUser(JSON.parse(storedUser));
      }

    }
    setLoading(false);
  }, []);

  const login = async (username: string, password: string) => {
    // Simulación de una llamada a la API
    // Reemplaza esto con tu lógica de fetch real
    if (username === 'test' && password === 'test') {
      
      // -- INICIO DE CÓDIGO REAL (REEMPLAZA LA SIMULACIÓN) --
      /*
      try {
        const response = await fetch(`${API_URL}/login`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ username, password }),
        });

        if (!response.ok) {
          throw new Error('Credenciales incorrectas');
        }

        const data: AuthResponse = await response.json();
        
        // Guarda el token y el usuario
        setToken(data.token);
        setUser(data.user);

        // Guarda en cookie para el Middleware y en localStorage para el Context
        Cookie.set('auth-token', data.token, { expires: 7 }); // Cookie expira en 7 días
        localStorage.setItem('user', JSON.stringify(data.user));

        router.push('/feed');

      } catch (error) {
        console.error(error);
        alert('Error al iniciar sesión');
      }
      */
      // -- FIN DE CÓDIGO REAL --

      // -- INICIO DE SIMULACIÓN (BORRAR LUEGO) --
      const simulatedUser: User = { id: '1', name: 'Alice Smith', username: '@asmith' };
      const simulatedToken = 'fake-jwt-token';
      
      setToken(simulatedToken);
      setUser(simulatedUser);
      Cookie.set('auth-token', simulatedToken, { expires: 7 });
      localStorage.setItem('user', JSON.stringify(simulatedUser));
      router.push('/feed'); [cite_start]// Redirige al feed después del login [cite: 18]
      // -- FIN DE SIMULACIÓN --

    } else {
      alert('Credenciales incorrectas');
    }
  };

  const logout = () => {
    setUser(null);
    setToken(null);
    Cookie.remove('auth-token');
    localStorage.removeItem('user');
    router.push('/login');
  };

  return (
    <AuthContext.Provider value={{ user, token, loading, login, logout }}>
      {!loading && children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (context === undefined) {
    throw new Error('useAuth debe ser usado dentro de un AuthProvider');
  }
  return context;
};
```

#### `src/app/layout.tsx`

Ahora, envuelve tu aplicación con el `AuthProvider`.

```tsx
import type { Metadata } from 'next';
import { Inter } from 'next/font/google';
import './globals.css';
import { AuthProvider } from '@/context/AuthContext'; // Importa el provider

const inter = Inter({ subsets: ['latin'] });

export const metadata: Metadata = {
  title: 'Preparcial Next.js',
  description: 'App de Posts y Comentarios',
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="es">
      <body className={inter.className}>
        <AuthProvider> {/* Envuelve tu aplicación */}
          <div className="min-h-screen bg-gray-50">{children}</div>
        </AuthProvider>
      </body>
    </html>
  );
}
```

-----

### Fase 3: Rutas Protegidas (Middleware)

#### `src/middleware.ts`

Este archivo (en la raíz de `src/`) protegerá tus rutas.

```typescript
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token');
  const { pathname } = request.nextUrl;

  const protectedRoutes = ['/feed', '/post'];
  const isProtectedRoute = protectedRoutes.some(route => pathname.startsWith(route));

  // Si intenta acceder a una ruta protegida sin token
  if (isProtectedRoute && !token) {
    const url = request.nextUrl.clone();
    url.pathname = '/login';
    return NextResponse.redirect(url);
  }

  // Si intenta acceder a login teniendo un token
  if (pathname === '/login' && token) {
    const url = request.nextUrl.clone();
    url.pathname = '/feed';
    return NextResponse.redirect(url);
  }

  return NextResponse.next();
}

// Configuración del Matcher
export const config = {
  matcher: [
    /*
     * Coincide con todas las rutas de solicitud excepto las de:
     * - api (rutas API)
     * - _next/static (archivos estáticos)
     * - _next/image (imágenes de optimización)
     * - favicon.ico (icono de favicon)
     */
    '/((?!api|_next/static|_next/image|favicon.ico).*)',
  ],
};
```

-----

### Fase 4: Desarrollo de Pantallas (Rutas)

#### 1\. Pantalla de Login

#### `src/app/login/page.tsx`

Esta es la página de inicio de sesión.

```tsx
'use client';

import { useState } from 'react';
import { useAuth } from '@/context/AuthContext';

export default function LoginPage() {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const { login } = useAuth();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    try {
      await login(username, password);
    } catch (error) {
      console.error('Error de login:', error);
      alert('Fallo al iniciar sesión');
    }
  };

  return (
    <div className="flex items-center justify-center min-h-screen bg-gray-100">
      <div className="w-full max-w-md p-8 space-y-6 bg-white rounded-lg shadow-md">
        <h2 className="text-2xl font-bold text-center text-gray-900">
          Iniciar Sesión
        </h2>
        <form onSubmit={handleSubmit} className="space-y-6">
          <div>
            <label
              htmlFor="username"
              className="block text-sm font-medium text-gray-700"
            >
              Usuario (email o @usuario)
            </label>
            <input
              id="username"
              name="username"
              type="text"
              required
              value={username}
              onChange={(e) => setUsername(e.target.value)}
              className="w-full px-3 py-2 mt-1 text-gray-900 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500"
              placeholder="Escribe 'test'"
            />
          </div>
          <div>
            <label
              htmlFor="password"
              className="block text-sm font-medium text-gray-700"
            >
              Contraseña
            </label>
            <input
              id="password"
              name="password"
              type="password"
              required
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              className="w-full px-3 py-2 mt-1 text-gray-900 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500"
              placeholder="Escribe 'test'"
            />
          </div>
          <div>
            <button
              type="submit"
              className="w-full px-4 py-2 font-medium text-white bg-indigo-600 rounded-md hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
            >
              Ingresar
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

#### 2\. Pantalla de Feed (`src/app/feed/page.tsx`)

Esta página requiere varios componentes.

#### `src/components/layout/UserInfo.tsx`

Componente para mostrar al usuario autenticado.

```tsx
'use client';

import { useAuth } from '@/context/AuthContext';

export default function UserInfo() {
  const { user, logout } = useAuth();

  if (!user) return null;

  return (
    <div className="flex items-center justify-between p-4 bg-white border rounded-lg shadow-sm">
      <div className="flex items-center space-x-3">
        [cite_start]{/* Avatar Simulado [cite: 27] */}
        <div className="flex items-center justify-center w-10 h-10 text-white bg-purple-600 rounded-full">
          {user.name.substring(0, 2).toUpperCase()}
        </div>
        <div>
          <div className="font-semibold text-gray-900">{user.name}</div>
          <div className="text-sm text-gray-500">{user.username}</div>
        </div>
      </div>
      <button
        onClick={logout}
        className="px-3 py-1 text-sm font-medium text-red-600 bg-red-100 rounded-md hover:bg-red-200"
      >
        Salir
      </button>
    </div>
  );
}
```

#### `src/components/posts/CreatePost.tsx`

Componente para crear un nuevo post.

```tsx
'use client';

import { useState } from 'react';
import { useAuth } from '@/context/AuthContext';

export default function CreatePost() {
  const [content, setContent] = useState('');
  const { user, token } = useAuth(); // Necesitas el token para la API

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!content.trim() || !token) return;

    console.log('Enviando post:', content);
    console.log('Con token:', token);
    
    // --- Lógica para llamar a la API (POST /posts) ---
    /*
    try {
      const response = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/posts`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${token}` // Envía el token
        },
        body: JSON.stringify({ content }),
      });

      if (!response.ok) throw new Error('Error al crear el post');

      // Limpia el formulario y (idealmente) actualiza la lista de posts
      setContent('');
      // router.refresh(); o una función para recargar los posts

    } catch (error) {
      console.error(error);
      alert('No se pudo crear el post');
    }
    */

    alert('Post creado (simulación)');
    setContent('');
  };

  return (
    <form
      onSubmit={handleSubmit}
      className="p-4 bg-white border rounded-lg shadow-sm"
    >
      <div className="flex space-x-3">
        [cite_start]{/* Avatar Simulado [cite: 31] */}
        <div className="flex items-center justify-center w-10 h-10 text-white bg-purple-600 rounded-full">
          {user?.name.substring(0, 2).toUpperCase()}
        </div>
        <textarea
          value={content}
          onChange={(e) => setContent(e.target.value)}
          className="flex-1 w-full p-2 text-gray-900 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-indigo-500"
          rows={3}
          [cite_start]placeholder={`¿Qué estás pensando, ${user?.name}?`} // [cite: 30]
        />
      </div>
      <div className="flex justify-end mt-3">
        <button
          type="submit"
          [cite_start]className="px-4 py-2 font-medium text-white bg-blue-600 rounded-md hover:bg-blue-700" // [cite: 32]
        >
          ENVIAR
        </button>
      </div>
    </form>
  );
}
```

#### `src/components/posts/PostCard.tsx`

Componente para un solo post en la lista.

```tsx
import Link from 'next/link';
import { Post } from '@/lib/types';

interface PostCardProps {
  post: Post;
}

export default function PostCard({ post }: PostCardProps) {
  return (
    <div className="p-4 bg-white border rounded-lg shadow-sm">
      <div className="flex items-center space-x-3">
        [cite_start]{/* Avatar Simulado [cite: 35] */}
        <div className="flex items-center justify-center w-10 h-10 text-white bg-purple-600 rounded-full">
          {post.author.name.substring(0, 2).toUpperCase()}
        </div>
        <div>
          <div className="font-semibold text-gray-900">{post.author.name}</div>
          <div className="text-sm text-gray-500">{post.author.username}</div>
        </div>
      </div>
      [cite_start]<p className="mt-3 text-gray-800">{post.content}</p> {/* [cite: 37] */}
      <div className="mt-3">
        <Link
          href={`/post/${post.id}`}
          className="text-sm font-medium text-blue-600 hover:underline"
        >
          [cite_start]{post.commentCount} comentarios {/* [cite: 38] */}
        </Link>
      </div>
    </div>
  );
}
```

#### `src/components/posts/PostList.tsx`

Componente que obtiene y muestra la lista de posts.

```tsx
'use client';

import { useEffect, useState } from 'react';
import { Post } from '@/lib/types';
import PostCard from './PostCard';

// Datos simulados (reemplazar con fetch)
const simulatedPosts: Post[] = [
  {
    id: '1',
    [cite_start]content: 'Primer post de Alice', // [cite: 37]
    createdAt: '2025-11-10T10:00:00Z',
    [cite_start]author: { id: '1', name: 'Alice Smith', username: '@asmith' }, // [cite: 34, 36]
    [cite_start]commentCount: 2, // [cite: 38]
  },
  {
    id: '2',
    content: 'Segundo post, probando Next.js',
    createdAt: '2025-11-09T14:30:00Z',
    author: { id: '2', name: 'Bob Johnson', username: '@bjohnson' },
    commentCount: 0,
  },
];

export default function PostList() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // --- Lógica para llamar a la API (GET /posts) ---
    /*
    const fetchPosts = async () => {
      try {
        const response = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/posts`);
        if (!response.ok) throw new Error('Error al cargar posts');
        const data: Post[] = await response.json();
        setPosts(data);
      } catch (error) {
        console.error(error);
      } finally {
        setLoading(false);
      }
    };
    fetchPosts();
    */

    // Simulación
    setPosts(simulatedPosts);
    setLoading(false);
  }, []);

  if (loading) return <p>Cargando posts...</p>;

  return (
    <div className="space-y-4">
      {posts.map((post) => (
        <PostCard key={post.id} post={post} />
      ))}
    </div>
  );
}
```

#### `src/app/feed/page.tsx` (Página principal del Feed)

Finalmente, la página que une los componentes del feed.

```tsx
import UserInfo from '@/components/layout/UserInfo';
import CreatePost from '@/components/posts/CreatePost';
import PostList from '@/components/posts/PostList';

export default function FeedPage() {
  return (
    <div className="max-w-2xl min-h-screen p-4 mx-auto">
      {/* Usamos un layout de grilla para el sidebar y el contenido */}
      <div className="grid grid-cols-1 gap-6 md:grid-cols-3">
        
        {/* Columna Izquierda (Sidebar) */}
        <aside className="md:col-span-1">
          [cite_start]<UserInfo /> {/* [cite: 26] */}
        </aside>

        {/* Columna Derecha (Feed Principal) */}
        <main className="space-y-6 md:col-span-2">
          [cite_start]<CreatePost /> {/* [cite: 29] */}
          [cite_start]<PostList /> {/* [cite: 33] */}
        </main>

      </div>
    </div>
  );
}
```

#### 3\. Pantalla de Detalle de Comentarios

#### `src/app/post/[id]/page.tsx`

Esta es la página de detalle del post y sus comentarios.

```tsx
'use client';

import { useEffect, useState } from 'react';
import { useParams } from 'next/navigation';
import { Post, Comment } from '@/lib/types';

import UserInfo from '@/components/layout/UserInfo';
import PostCard from '@/components/posts/PostCard'; // Reutilizamos PostCard para mostrar el post
import CreateComment from '@/components/comments/CreateComment';
import CommentList from '@/components/comments/CommentList';

// Datos simulados (reemplazar con fetch)
const simulatedPost: Post = {
  id: '1',
  [cite_start]content: 'Primer post de Alice', // [cite: 50]
  createdAt: '2025-11-10T10:00:00Z',
  [cite_start]author: { id: '1', name: 'Alice Smith', username: '@asmith' }, // [cite: 48, 49]
  [cite_start]commentCount: 2, // [cite: 52]
};

const simulatedComments: Comment[] = [
  {
    id: 'c1',
    [cite_start]content: '¡Buen post, Alice!', // [cite: 59]
    [cite_start]createdAt: 'hace 6 dias', // [cite: 59]
    [cite_start]author: { id: '3', name: 'Natalia Martinez', username: '@nmartinez' }, // [cite: 59]
  },
  {
    id: 'c2',
    [cite_start]content: 'Gracias por compartir.', // [cite: 60]
    [cite_start]createdAt: 'hace 6 dias', // [cite: 60]
    [cite_start]author: { id: '3', name: 'Natalia Martinez', username: '@nmartinez' }, // [cite: 60]
  },
];

export default function PostDetailPage() {
  const params = useParams();
  const id = params.id as string;

  const [post, setPost] = useState<Post | null>(null);
  const [comments, setComments] = useState<Comment[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (!id) return;

    const fetchData = async () => {
      setLoading(true);
      // --- Lógica para llamar a la API (GET /posts/:id y GET /posts/:id/comments) ---
      /*
      try {
        const [postRes, commentsRes] = await Promise.all([
          fetch(`${process.env.NEXT_PUBLIC_API_URL}/posts/${id}`),
          fetch(`${process.env.NEXT_PUBLIC_API_URL}/posts/${id}/comments`),
        ]);

        if (!postRes.ok || !commentsRes.ok) {
          throw new Error('Error al cargar los datos');
        }

        const postData = await postRes.json();
        const commentsData = await commentsRes.json();

        setPost(postData);
        setComments(commentsData);

      } catch (error) {
        console.error(error);
      } finally {
        setLoading(false);
      }
      */
      
      // Simulación
      setPost(simulatedPost);
      setComments(simulatedComments);
      setLoading(false);
    };

    fetchData();
  }, [id]);

  if (loading) return <p>Cargando post...</p>;
  if (!post) return <p>Post no encontrado</p>;

  return (
    <div className="max-w-2xl min-h-screen p-4 mx-auto">
      <div className="grid grid-cols-1 gap-6 md:grid-cols-3">
        
        {/* Columna Izquierda (Sidebar) */}
        <aside className="md:col-span-1">
          [cite_start]<UserInfo /> {/* [cite: 41] */}
        </aside>

        {/* Columna Derecha (Contenido) */}
        <main className="space-y-6 md:col-span-2">
          [cite_start]{/* [cite: 46] */}
          <PostCard post={post} /> 
          
          [cite_start]{/* [cite: 53] */}
          <CreateComment postId={post.id} />
          
          [cite_start]{/* [cite: 56] */}
          <CommentList comments={comments} /> 
        </main>

      </div>
    </div>
  );
}

```

#### `src/components/comments/CreateComment.tsx`

Componente para el formulario de nuevo comentario.

```tsx
'use client';

import { useState } from 'react';
import { useAuth } from '@/context/AuthContext';

export default function CreateComment({ postId }: { postId: string }) {
  const [content, setContent] = useState('');
  const { user, token } = useAuth();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!content.trim() || !token) return;

    console.log(`Enviando comentario al post ${postId}:`, content);
    
    // --- Lógica para llamar a la API (POST /posts/:id/comments) ---
    /*
    try {
      const response = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/posts/${postId}/comments`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${token}`
        },
        body: JSON.stringify({ content }),
      });

      if (!response.ok) throw new Error('Error al crear el comentario');

      setContent('');
      // Recargar comentarios...
      
    } catch (error) {
      console.error(error);
    }
    */
    
    alert('Comentario creado (simulación)');
    setContent('');
  };

  return (
    <form
      onSubmit={handleSubmit}
      className="p-4 bg-white border rounded-lg shadow-sm"
    >
      <div className="flex space-x-3">
        [cite_start]{/* Avatar Simulado [cite: 55] */}
        <div className="flex items-center justify-center w-10 h-10 text-white bg-purple-600 rounded-full">
          {user?.name.substring(0, 2).toUpperCase()}
        </div>
        <textarea
          value={content}
          onChange={(e) => setContent(e.target.value)}
          className="flex-1 w-full p-2 text-gray-900 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-indigo-500"
          rows={3}
          [cite_start]placeholder={`¿Qué estás pensando, ${user?.name}?`} // [cite: 54]
        />
      </div>
      <div className="flex justify-end mt-3">
        <button
          type="submit"
          [cite_start]className="px-4 py-2 font-medium text-white bg-blue-600 rounded-md hover:bg-blue-700"
        >
          ENVIAR
        </button>
      </div>
    </form>
  );
}
```

#### `src/components/comments/CommentList.tsx`

Componente para mostrar la lista de comentarios.

```tsx
import { Comment } from '@/lib/types';

export default function CommentList({ comments }: { comments: Comment[] }) {
  return (
    <div className="p-4 bg-white border rounded-lg shadow-sm space-y-4">
      <h3 className="text-lg font-semibold text-gray-900">Comentarios</h3>
      {comments.length === 0 ? (
        <p className="text-gray-500">No hay comentarios aún.</p>
      ) : (
        <div className="space-y-4">
          {comments.map((comment) => (
            <div key={comment.id} className="flex space-x-3">
              [cite_start]{/* Avatar Simulado [cite: 57, 58] */}
              <div className="flex items-center justify-center w-10 h-10 text-white bg-purple-600 rounded-full">
                {comment.author.name.substring(0, 2).toUpperCase()}
              </div>
              <div className="flex-1">
                <div className="p-3 bg-gray-100 rounded-lg">
                  <div className="flex items-baseline space-x-2">
                    <span className="font-semibold text-gray-900">
                      {comment.author.name}
                    </span>
                    <span className="text-sm text-gray-500">
                      {comment.author.username}
                    </span>
                    <span className="text-xs text-gray-400">
                      · {comment.createdAt}
                    </span>
                  </div>
                  <p className="mt-1 text-gray-800">{comment.content}</p>
                </div>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

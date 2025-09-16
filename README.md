[index.html](https://github.com/user-attachments/files/22354657/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Detalle Especial</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a0033, #330066, #660099);
            color: #fff;
            overflow: hidden;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
        }
        
        /* Estrellas de fondo */
        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }
        
        .star {
            position: absolute;
            background-color: #fff;
            border-radius: 50%;
            animation: twinkle 4s infinite ease-in-out;
        }
        
        @keyframes twinkle {
            0%, 100% { opacity: 0.3; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.2); }
        }
        
        /* Pétalos de rosa */
        .petal {
            position: absolute;
            width: 15px;
            height: 15px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23ff1493"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>') no-repeat center;
            background-size: contain;
            opacity: 0.8;
            animation: fall linear forwards;
            z-index: 1;
        }
        
        @keyframes fall {
            0% {
                transform: translateY(-100px) rotate(0deg);
                opacity: 0.8;
            }
            100% {
                transform: translateY(calc(100vh + 100px)) rotate(360deg);
                opacity: 0;
            }
        }
        
        /* Corazones flotantes */
        .floating-heart {
            position: absolute;
            width: 20px;
            height: 20px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23ff1493"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>') no-repeat center;
            background-size: contain;
            opacity: 0.7;
            animation: float-up 8s linear infinite;
            z-index: 1;
        }
        
        @keyframes float-up {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.7;
            }
            90% {
                opacity: 0.7;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }
        
        /* Páginas */
        .pagina {
            display: none;
            width: 100%;
            height: 100vh;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: relative;
            z-index: 10;
            padding: 20px;
        }
        
        .pagina.active {
            display: flex;
        }
        
        /* Página 1 */
        .pagina1 {
            background: radial-gradient(ellipse at center, rgba(255, 20, 147, 0.2), transparent 70%);
        }
        
        .titulo {
            font-size: 4.5rem;
            margin-bottom: 3rem;
            text-align: center;
            background: linear-gradient(45deg, #ff1493, #ff69b4, #ff1493, #ff69b4);
            background-size: 300% 300%;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 0 20px rgba(255, 20, 147, 0.5);
            animation: glow 3s ease-in-out infinite alternate, gradient 5s ease infinite;
            letter-spacing: 3px;
            font-weight: bold;
        }
        
        @keyframes glow {
            from { filter: drop-shadow(0 0 15px rgba(255, 20, 147, 0.7)); }
            to { filter: drop-shadow(0 0 25px rgba(255, 20, 147, 0.9)) drop-shadow(0 0 35px rgba(255, 105, 180, 0.5)); }
        }
        
        @keyframes gradient {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        
        .btn {
            padding: 20px 60px;
            font-size: 1.5rem;
            background: linear-gradient(45deg, #ff1493, #ff69b4);
            border: none;
            border-radius: 50px;
            color: white;
            cursor: pointer;
            transition: all 0.4s ease;
            box-shadow: 0 10px 30px rgba(255, 20, 147, 0.4);
            text-transform: uppercase;
            letter-spacing: 2px;
            font-weight: bold;
            position: relative;
            overflow: hidden;
        }
        
        .btn:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transition: left 0.5s;
        }
        
        .btn:hover:before {
            left: 100%;
        }
        
        .btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(255, 20, 147, 0.6);
        }
        
        /* Página 2 */
        .pagina2 {
            background: radial-gradient(ellipse at center, rgba(255, 20, 147, 0.1), transparent 70%);
        }
        
        /* Marco de enredaderas de rosas */
        .carta-container {
            width: 85%;
            max-width: 800px;
            background: rgba(20, 10, 40, 0.8);
            border-radius: 30px;
            padding: 60px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.5);
            z-index: 20;
            position: relative;
            backdrop-filter: blur(10px);
            border: 2px solid rgba(255, 20, 147, 0.3);
            overflow: hidden;
        }
        
        /* Efectos decorativos adicionales para la carta */
        .carta-container:after {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255, 20, 147, 0.1) 0%, transparent 70%);
            animation: rotate 20s linear infinite;
            z-index: -1;
        }
        
        .carta-container:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: 
                radial-gradient(circle at 20% 20%, rgba(255, 20, 147, 0.2) 0%, transparent 30%),
                radial-gradient(circle at 80% 80%, rgba(255, 105, 180, 0.2) 0%, transparent 30%),
                radial-gradient(circle at 40% 60%, rgba(255, 20, 147, 0.15) 0%, transparent 40%);
            animation: pulse 4s ease-in-out infinite;
            z-index: -1;
        }
        
        @keyframes rotate {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 0.5; }
            50% { opacity: 0.8; }
        }
        
        /* Decoración de enredaderas de rosas realistas */
        .rose-vine-frame {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }
        
        .rose-vine {
            position: absolute;
            width: 100px;
            height: 100px;
            background-size: contain;
            background-repeat: no-repeat;
            opacity: 0.9;
            animation: float 8s ease-in-out infinite;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-8px) rotate(3deg); }
        }
        
        /* Rosas realistas con diseños mejorados */
        .rose-vine:nth-child(1) {
            top: -40px;
            left: -40px;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%23d32f2f" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%23f44336" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%23ffcdd2" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23ffffff" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 0s;
            transform: rotate(-15deg);
        }
        
        .rose-vine:nth-child(2) {
            top: -40px;
            right: -40px;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%238e24aa" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%23ab47bc" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%23ce93d8" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23e1bee7" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 0.5s;
            transform: rotate(15deg);
        }
        
        .rose-vine:nth-child(3) {
            bottom: -40px;
            left: -40px;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%231976d2" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%232196f3" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%2364b5f6" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23bbdefb" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 1s;
            transform: rotate(-30deg);
        }
        
        .rose-vine:nth-child(4) {
            bottom: -40px;
            right: -40px;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%23c2185b" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%23e91e63" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%23f06292" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23f8bbd0" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 1.5s;
            transform: rotate(30deg);
        }
        
        .rose-vine:nth-child(5) {
            top: -30px;
            left: 20%;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%237b1fa2" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%239c27b0" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%23b39ddb" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23d1c4e9" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 2s;
            transform: rotate(-5deg);
        }
        
        .rose-vine:nth-child(6) {
            top: -30px;
            left: 50%;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%235e35b1" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%237e57c2" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%239575cd" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23c5cae9" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 2.5s;
            transform: rotate(5deg);
        }
        
        .rose-vine:nth-child(7) {
            top: -30px;
            left: 80%;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%23d84315" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%23ff5722" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%23ff7043" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23ffccbc" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 3s;
            transform: rotate(-8deg);
        }
        
        .rose-vine:nth-child(8) {
            bottom: -30px;
            left: 20%;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%230288d1" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%2303a9f4" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%2329b6f6" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%2381d4fa" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 3.5s;
            transform: rotate(8deg);
        }
        
        .rose-vine:nth-child(9) {
            bottom: -30px;
            left: 50%;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%233867d6" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%234f83cc" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%237986cb" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23c5cae9" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 4s;
            transform: rotate(-5deg);
        }
        
        .rose-vine:nth-child(10) {
            bottom: -30px;
            left: 80%;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120"><g><path fill="%23ad1457" d="M60,110 C30,110 10,90 10,60 C10,30 30,10 60,10 C90,10 110,30 110,60 C110,90 90,110 60,110 Z"/><path fill="%23c2185b" d="M60,100 C35,100 20,85 20,60 C20,35 35,20 60,20 C85,20 100,35 100,60 C100,85 85,100 60,100 Z"/><path fill="%23d81b60" d="M60,85 C45,85 30,70 30,55 C30,40 45,25 60,25 C75,25 90,40 90,55 C90,70 75,85 60,85 Z"/><path fill="%23f8bbd0" d="M60,70 C50,70 40,60 40,50 C40,40 50,30 60,30 C70,30 80,40 80,50 C80,60 70,70 60,70 Z"/></g></svg>');
            animation-delay: 4.5s;
            transform: rotate(5deg);
        }
        
        .carta {
            position: relative;
            z-index: 2;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            padding: 30px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: inset 0 0 20px rgba(255, 20, 147, 0.1);
        }
        
        .carta textarea {
            width: 100%;
            min-height: 350px;
            background: transparent;
            border: none;
            color: #f8f8f8;
            font-size: 1.4rem;
            line-height: 1.8;
            resize: none;
            outline: none;
            font-family: 'Georgia', serif;
            text-align: justify;
        }
        
        /* Páginas de decisión */
        .pagina3, .pagina4, .pagina5, .pagina6, .pagina7, .pagina8, .pagina9, .pagina10, .pagina11, .pagina12 {
            background: radial-gradient(ellipse at center, rgba(255, 20, 147, 0.2), transparent 70%);
        }
        
        .corazon-container {
            position: relative;
            width: 400px;
            height: 400px;
            margin-bottom: 3rem;
            filter: drop-shadow(0 0 30px rgba(255, 20, 147, 0.7));
        }
        
        .corazon {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23ff1493"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>') no-repeat center;
            background-size: contain;
            animation: latido 2s ease-in-out infinite;
        }
        
        @keyframes latido {
            0% { transform: scale(1); }
            14% { transform: scale(1.15); }
            28% { transform: scale(1); }
            42% { transform: scale(1.2); }
            70% { transform: scale(1); }
        }
        
        .corazon-roto {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><g fill="%23ff1493"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" transform="translate(-2,0)"/><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.a81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" transform="translate(2,0)"/></g></svg>') no-repeat center;
            background-size: contain;
            animation: latido 2s ease-in-out infinite;
        }
        
        .mensaje-final {
            font-size: 3.5rem;
            text-align: center;
            background: linear-gradient(45deg, #ff1493, #ff69b4, #ff1493);
            background-size: 300% 300%;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 0 15px rgba(255, 20, 147, 0.5);
            max-width: 80%;
            line-height: 1.4;
            font-weight: bold;
            letter-spacing: 2px;
            animation: gradient 5s ease infinite;
        }
        
        .mensaje-triste {
            font-size: 3.5rem;
            text-align: center;
            background: linear-gradient(45deg, #6a6a6a, #9e9e9e, #6a6a6a);
            background-size: 300% 300%;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 0 15px rgba(100, 100, 100, 0.5);
            max-width: 80%;
            line-height: 1.4;
            font-weight: bold;
            letter-spacing: 2px;
            animation: gradient 5s ease infinite;
        }
        
        /* Emojis */
        .emojis {
            font-size: 4rem;
            margin-top: 20px;
            text-align: center;
        }
        
        /* Navegación */
        .nav-buttons {
            display: flex;
            gap: 30px;
            margin-top: 30px;
            position: relative;
            z-index: 3;
        }
        
        .btn-nav {
            padding: 15px 35px;
            background: rgba(255, 20, 147, 0.2);
            border: 2px solid rgba(255, 20, 147, 0.5);
            color: #ff69b4;
            border-radius: 30px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1.2rem;
            font-weight: bold;
            letter-spacing: 1px;
        }
        
        .btn-nav:hover {
            background: rgba(255, 20, 147, 0.3);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(255, 20, 147, 0.4);
        }
        
        /* Botones de decisión */
        .decision-buttons {
            display: flex;
            gap: 40px;
            margin-top: 30px;
        }
        
        .btn-decision {
            padding: 18px 50px;
            font-size: 1.5rem;
            background: linear-gradient(45deg, #ff1493, #ff69b4);
            border: none;
            border-radius: 50px;
            color: white;
            cursor: pointer;
            transition: all 0.4s ease;
            box-shadow: 0 10px 30px rgba(255, 20, 147, 0.4);
            font-weight: bold;
            position: relative;
            overflow: hidden;
        }
        
        .btn-decision.no {
            background: linear-gradient(45deg, #6a6a6a, #9e9e9e);
            box-shadow: 0 10px 30px rgba(100, 100, 100, 0.4);
        }
        
        .btn-decision:before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transition: left 0.5s;
        }
        
        .btn-decision:hover:before {
            left: 100%;
        }
        
        .btn-decision:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(255, 20, 147, 0.6);
        }
        
        .btn-decision.no:hover {
            box-shadow: 0 15px 35px rgba(100, 100, 100, 0.6);
        }
        
        /* Fuegos artificiales */
        .firework {
            position: absolute;
            width: 6px;
            height: 6px;
            border-radius: 50%;
            z-index: 5;
        }
        
        .firework-cohet {
            background-color: #fff;
            box-shadow: 0 0 10px 2px rgba(255, 255, 255, 0.8);
            animation: cohet 1.5s ease-out forwards;
        }
        
        @keyframes cohet {
            0% {
                transform: translateY(0);
                opacity: 1;
            }
            100% {
                transform: translateY(-50vh); /* Sube hasta la mitad de la pantalla */
                opacity: 0;
            }
        }
        
        .heart-explosion {
            position: absolute;
            width: 60px;
            height: 60px;
            background-size: contain;
            background-repeat: no-repeat;
            animation: heart-explode 2s ease-out forwards;
            z-index: 5;
        }
        
        @keyframes heart-explode {
            0% {
                transform: scale(0);
                opacity: 1;
            }
            50% {
                transform: scale(1.8);
                opacity: 1;
            }
            100% {
                transform: scale(3.5);
                opacity: 0;
            }
        }
        
        /* Partículas de corazón */
        .heart-particle {
            position: absolute;
            width: 20px;
            height: 20px;
            background-size: contain;
            background-repeat: no-repeat;
            animation: particle-float 3s ease-out forwards;
            z-index: 5;
        }
        
        @keyframes particle-float {
            0% {
                transform: translate(0, 0) scale(1);
                opacity: 1;
            }
            100% {
                transform: translate(var(--x), var(--y)) scale(0.3);
                opacity: 0;
            }
        }
        
        /* Chispas */
        .spark {
            position: absolute;
            width: 3px;
            height: 3px;
            background-color: #fff;
            border-radius: 50%;
            animation: spark-fall linear forwards;
            z-index: 4;
        }
        
        @keyframes spark-fall {
            0% {
                transform: translateY(0) translateX(0);
                opacity: 1;
            }
            100% {
                transform: translateY(100px) translateX(var(--x));
                opacity: 0;
            }
        }
        
        /* Efecto de brillo romántico */
        .romantic-glow {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at var(--x) var(--y), rgba(255, 20, 147, 0.3) 0%, transparent 70%);
            pointer-events: none;
            z-index: 1;
            opacity: 0;
            transition: opacity 0.5s;
        }
        
        .romantic-glow.active {
            opacity: 1;
        }
        
        /* Ondas de amor */
        .love-wave {
            position: absolute;
            border-radius: 50%;
            border: 2px solid rgba(255, 20, 147, 0.7);
            animation: wave-expand 3s ease-out forwards;
            z-index: 3;
        }
        
        @keyframes wave-expand {
            0% {
                width: 0;
                height: 0;
                opacity: 1;
            }
            100% {
                width: 300px;
                height: 300px;
                opacity: 0;
            }
        }
        
        /* Corazones rotos */
        .broken-heart {
            position: absolute;
            width: 60px;
            height: 60px;
            background-size: contain;
            background-repeat: no-repeat;
            animation: broken-heart-fall 3s ease-in forwards;
            z-index: 5;
        }
        
        @keyframes broken-heart-fall {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100px) rotate(15deg);
                opacity: 0;
            }
        }
    </style>
</head>
<body>
    <!-- Estrellas de fondo -->
    <div class="stars" id="stars"></div>
    
    <!-- Efecto de brillo romántico -->
    <div class="romantic-glow" id="romanticGlow"></div>
    
    <!-- Página 1: Portada -->
    <div class="pagina pagina1 active" id="pagina1">
        <h1 class="titulo">Esto es para ti</h1>
        <button class="btn" onclick="mostrarPagina(2)">Continuar</button>
    </div>
    
    <!-- Página 2: Carta -->
    <div class="pagina pagina2" id="pagina2">
        <div class="carta-container">
            <!-- Marco de enredaderas de rosas -->
            <div class="rose-vine-frame">
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
                <div class="rose-vine"></div>
            </div>
            
            <div class="carta">
                <textarea placeholder="Escribe tu carta aquí...">El 14 de septiembre hubiéramos cumplido un año y un mes… y no puedo dejar de pensar en todo lo que hemos vivido juntos. No ha sido un tiempo corto, fue un año lleno de momentos, recuerdos y sentimientos que marcaron mi vida, y en cada uno de ellos estuviste tú, la chica que amo muchísimo.
Quiero pedirte perdón, de corazón. Perdón por haber sido un novio inseguro e intenso. Reconozco que mis miedos a veces pesaron más que mi confianza en nosotros, y eso pudo lastimarte. Pero nunca fue mi intención hacerte sentir mal, solo me importabas tanto que no quería perderte.
La verdad es que te extraño demasiado. Eres la persona que me enseñó a amar de una manera única, la que me hacía sentir feliz con solo una palabra o un detalle. Nadie más ha ocupado ese lugar en mí, porque eres la única a la que amo con todo mi corazón.
No quiero quedarme en los errores del pasado, quiero que hablemos de cómo mejorar, de cómo volver a construir algo más bonito y fuerte. Yo estoy dispuesto a escucharte, a cambiar lo que deba cambiar, y a ser la mejor versión de mí para ti.
Si me das la oportunidad, quiero que lo intentemos de nuevo, paso a paso, con paciencia y amor, pero con la seguridad de que lo que siento por ti sigue intacto.
Te amo muchísimo, Karina, y siempre lo haré.</textarea>
            </div>
            <div class="nav-buttons">
                <button class="btn-nav" onclick="mostrarPagina(1)">Anterior</button>
                <button class="btn-nav" onclick="mostrarPagina(3)">Siguiente</button>
            </div>
        </div>
    </div>
    
    <!-- Página 3: Pregunta inicial -->
    <div class="pagina pagina3" id="pagina3">
        <div class="corazon-container">
            <div class="corazon"></div>
        </div>
        <h2 class="mensaje-final">¿Te gustaría intentarlo?</h2>
        
        <div class="decision-buttons">
            <button class="btn-decision" onclick="mostrarPagina(8)">Sí</button>
            <button class="btn-decision no" onclick="mostrarPagina(4)">No</button>
        </div>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(2)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 4: ¿Estás segura? -->
    <div class="pagina pagina4" id="pagina4">
        <div class="corazon-container">
            <div class="corazon-roto"></div>
        </div>
        <h2 class="mensaje-final">¿Estás segura?</h2>
        
        <div class="decision-buttons">
            <button class="btn-decision" onclick="mostrarPagina(5)">Sí</button>
            <button class="btn-decision no" onclick="mostrarPagina(12)">No</button>
        </div>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(3)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 5: Segura de tu decisión -->
    <div class="pagina pagina5" id="pagina5">
        <div class="corazon-container">
            <div class="corazon-roto"></div>
        </div>
        <h2 class="mensaje-final">¿Segura de tu decisión?</h2>
        
        <div class="decision-buttons">
            <button class="btn-decision" onclick="mostrarPagina(6)">Sí</button>
            <button class="btn-decision no" onclick="mostrarPagina(9)">No</button>
        </div>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(4)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 6: Última oportunidad -->
    <div class="pagina pagina6" id="pagina6">
        <div class="corazon-container">
            <div class="corazon-roto"></div>
        </div>
        <h2 class="mensaje-final">¿Última oportunidad?</h2>
        
        <div class="decision-buttons">
            <button class="btn-decision" onclick="mostrarPagina(7)">Sí</button>
            <button class="btn-decision no" onclick="mostrarPagina(8)">No</button>
        </div>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(5)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 7: Está bien -->
    <div class="pagina pagina7" id="pagina7">
        <div class="corazon-container">
            <div class="corazon-roto"></div>
        </div>
        <h2 class="mensaje-triste">Está bien</h2>
        
        <div class="emojis">😢 💔 😭</div>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(6)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 8: Respuesta Sí -->
    <div class="pagina pagina8" id="pagina8">
        <div class="corazon-container">
            <div class="corazon"></div>
        </div>
        <h2 class="mensaje-final">¡Siii! Sabía que lo harías ❤️</h2>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(3)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 9: Gracias. Te amo muchísimo -->
    <div class="pagina pagina9" id="pagina9">
        <div class="corazon-container">
            <div class="corazon-roto"></div>
        </div>
        <h2 class="mensaje-triste">Gracias. Te amo muchísimo ❤️</h2>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(5)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 10: ¿Estás muy segura? -->
    <div class="pagina pagina10" id="pagina10">
        <div class="corazon-container">
            <div class="corazon-roto"></div>
        </div>
        <h2 class="mensaje-final">¿Estás muy segura?</h2>
        
        <div class="decision-buttons">
            <button class="btn-decision" onclick="mostrarPagina(7)">Sí</button>
            <button class="btn-decision no" onclick="mostrarPagina(11)">No</button>
        </div>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(4)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 11: Por favor siiiii -->
    <div class="pagina pagina11" id="pagina11">
        <div class="corazon-container">
            <div class="corazon-roto"></div>
        </div>
        <h2 class="mensaje-triste">Por favor siiiii</h2>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(10)">Anterior</button>
        </div>
    </div>
    
    <!-- Página 12: Sabía que también querías intentarlo -->
    <div class="pagina pagina12" id="pagina12">
        <div class="corazon-container">
            <div class="corazon"></div>
        </div>
        <h2 class="mensaje-final">Sabía que también querías intentarlo ❤️</h2>
        
        <div class="nav-buttons">
            <button class="btn-nav" onclick="mostrarPagina(4)">Anterior</button>
        </div>
    </div>
    
    <script>
        // Crear estrellas de fondo
        function crearEstrellas() {
            const starsContainer = document.getElementById('stars');
            const starCount = 200;
            
            for (let i = 0; i < starCount; i++) {
                const star = document.createElement('div');
                star.classList.add('star');
                
                // Tamaño aleatorio
                const size = Math.random() * 3 + 1;
                star.style.width = `${size}px`;
                star.style.height = `${size}px`;
                
                // Posición aleatoria
                star.style.left = `${Math.random() * 100}%`;
                star.style.top = `${Math.random() * 100}%`;
                
                // Retraso de animación aleatorio
                star.style.animationDelay = `${Math.random() * 4}s`;
                
                starsContainer.appendChild(star);
            }
        }
        
        // Crear pétalos de rosa
        function crearPetalo() {
            const petal = document.createElement('div');
            petal.classList.add('petal');
            
            // Tamaño aleatorio
            const size = Math.random() * 15 + 10;
            petal.style.width = `${size}px`;
            petal.style.height = `${size}px`;
            
            // Posición horizontal aleatoria
            petal.style.left = `${Math.random() * 100}%`;
            
            // Duración de la caída aleatoria
            const duration = Math.random() * 10 + 10;
            petal.style.animationDuration = `${duration}s`;
            
            // Retraso aleatorio
            petal.style.animationDelay = `${Math.random() * 5}s`;
            
            document.body.appendChild(petal);
            
            // Eliminar después de la animación
            setTimeout(() => {
                petal.remove();
            }, (duration + 5) * 1000);
        }
        
        // Crear corazones flotantes
        function crearCorazonFlotante() {
            const heart = document.createElement('div');
            heart.classList.add('floating-heart');
            
            // Tamaño aleatorio
            const size = Math.random() * 20 + 15;
            heart.style.width = `${size}px`;
            heart.style.height = `${size}px`;
            
            // Posición horizontal aleatoria
            heart.style.left = `${Math.random() * 100}%`;
            
            // Duración de la caída aleatoria
            const duration = Math.random() * 8 + 8;
            heart.style.animationDuration = `${duration}s`;
            
            // Retraso aleatorio
            heart.style.animationDelay = `${Math.random() * 5}s`;
            
            document.body.appendChild(heart);
            
            // Eliminar después de la animación
            setTimeout(() => {
                heart.remove();
            }, (duration + 5) * 1000);
        }
        
        // Función para mostrar una página específica
        function mostrarPagina(numPagina) {
            // Ocultar todas las páginas
            document.querySelectorAll('.pagina').forEach(pagina => {
                pagina.classList.remove('active');
            });
            
            // Mostrar la página seleccionada
            document.getElementById(`pagina${numPagina}`).classList.add('active');
            
            // Activar fuegos artificiales en la página 2
            if (numPagina === 2) {
                iniciarFuegosArtificiales();
                iniciarCorazonesFlotantes();
            } else {
                detenerFuegosArtificiales();
                detenerCorazonesFlotantes();
            }
            
            // Efecto de brillo romántico en las páginas 3-12
            if (numPagina >= 3 && numPagina <= 12) {
                activarBrilloRomantico();
                crearOndasDeAmor();
                
                // Crear corazones rotos en las páginas 4, 5, 6, 7, 9, 10, 11
                if (numPagina >= 4 && numPagina <= 7 || numPagina >= 9 && numPagina <= 11) {
                    crearCorazonesRotos();
                }
                
                // Crear fuegos artificiales de celebración en las páginas 8 y 12
                if (numPagina === 8 || numPagina === 12) {
                    crearFuegosArtificialesCelebracion();
                }
            } else {
                desactivarBrilloRomantico();
            }
            
            // Pétalos en páginas 1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
            if (numPagina === 1 || numPagina >= 3) {
                iniciarPetalos();
            } else {
                detenerPetalos();
            }
        }
        
        // Variables para los fuegos artificiales
        let fuegosInterval;
        let petalosInterval;
        let corazonesFlotantesInterval;
        
        // Función para crear un fuego artificial
        function crearFuegoArtificial() {
            const x = Math.random() * window.innerWidth;
            const y = window.innerHeight - 50;
            
            // Crear el cohete
            const cohet = document.createElement('div');
            cohet.classList.add('firework', 'firework-cohet');
            cohet.style.left = `${x}px`;
            cohet.style.bottom = '0px';
            document.body.appendChild(cohet);
            
            // Crear chispas al subir
            for (let i = 0; i < 5; i++) {
                setTimeout(() => {
                    crearChispa(x, y - i * 40);
                }, i * 100);
            }
            
            // Después de que el cohete llegue a su punto máximo, crear la explosión
            setTimeout(() => {
                // Eliminar el cohete
                cohet.remove();
                
                // Crear la explosión de corazón
                const explosion = document.createElement('div');
                explosion.classList.add('heart-explosion');
                
                // Colores aleatorios para los corazones
                const colors = [
                    '#ff1493', // Rosa intenso
                    '#e60026', // Rojo
                    '#c71585', // Rosa medio
                    '#9d4edd', // Morado
                    '#740b99', // Morado intenso
                    '#ff006e', // Rosa fuerte
                    '#8338ec', // Violeta
                    '#3a0ca3', // Azul morado
                    '#f72585', // Rosa fuerte
                    '#b5179e'  // Morado rosa
                ];
                
                const randomColor = colors[Math.floor(Math.random() * colors.length)];
                
                // SVG del corazón con color aleatorio
                explosion.style.backgroundImage = `url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23${randomColor.substring(1)}"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>')`;
                
                explosion.style.left = `${x}px`;
                explosion.style.bottom = `${window.innerHeight / 2}px`; // Mitad de la pantalla
                document.body.appendChild(explosion);
                
                // Crear partículas de corazón
                crearParticulasCorazon(x, window.innerHeight / 2, randomColor);
                
                // Crear onda de amor
                crearOndaDeAmor(x, window.innerHeight / 2);
                
                // Eliminar la explosión después de la animación
                setTimeout(() => {
                    explosion.remove();
                }, 2000);
            }, 1000);
        }
        
        // Función para crear chispas
        function crearChispa(x, y) {
            const spark = document.createElement('div');
            spark.classList.add('spark');
            spark.style.left = `${x}px`;
            spark.style.bottom = `${y}px`;
            
            // Dirección aleatoria
            const tx = (Math.random() - 0.5) * 50;
            spark.style.setProperty('--x', `${tx}px`);
            
            // Duración aleatoria
            const duration = Math.random() * 0.5 + 0.5;
            spark.style.animationDuration = `${duration}s`;
            
            document.body.appendChild(spark);
            
            // Eliminar después de la animación
            setTimeout(() => {
                spark.remove();
            }, duration * 1000);
        }
        
        // Función para crear partículas de corazón
        function crearParticulasCorazon(x, y, color) {
            const particleCount = 30;
            
            for (let i = 0; i < particleCount; i++) {
                const particle = document.createElement('div');
                particle.classList.add('heart-particle');
                
                // SVG del corazón con el mismo color
                particle.style.backgroundImage = `url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="%23${color.substring(1)}"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.a81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/></svg>')`;
                
                // Posición inicial
                particle.style.left = `${x}px`;
                particle.style.top = `${y}px`;
                
                // Dirección aleatoria
                const angle = Math.random() * Math.PI * 2;
                const distance = 50 + Math.random() * 200;
                const tx = Math.cos(angle) * distance;
                const ty = Math.sin(angle) * distance;
                
                particle.style.setProperty('--x', `${tx}px`);
                particle.style.setProperty('--y', `${ty}px`);
                
                // Tamaño aleatorio
                const size = Math.random() * 15 + 10;
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                
                // Retraso aleatorio
                particle.style.animationDelay = `${Math.random() * 0.5}s`;
                
                document.body.appendChild(particle);
                
                // Eliminar después de la animación
                setTimeout(() => {
                    particle.remove();
                }, 3000);
            }
        }
        
        // Función para crear una onda de amor
        function crearOndaDeAmor(x, y) {
            const wave = document.createElement('div');
            wave.classList.add('love-wave');
            wave.style.left = `${x - 150}px`;
            wave.style.top = `${y - 150}px`;
            document.body.appendChild(wave);
            
            // Eliminar después de la animación
            setTimeout(() => {
                wave.remove();
            }, 3000);
        }
        
        // Función para crear múltiples ondas de amor (páginas 3-12)
        function crearOndasDeAmor() {
            const corazonContainer = document.querySelector('.corazon-container');
            if (!corazonContainer) return;
            
            const rect = corazonContainer.getBoundingClientRect();
            const centerX = rect.left + rect.width / 2;
            const centerY = rect.top + rect.height / 2;
            
            for (let i = 0; i < 5; i++) {
                setTimeout(() => {
                    crearOndaDeAmor(centerX, centerY);
                }, i * 1000);
            }
        }
        
        // Iniciar los fuegos artificiales
        function iniciarFuegosArtificiales() {
            // Crear fuegos artificiales cada 800ms (reducido para evitar lag)
            fuegosInterval = setInterval(crearFuegoArtificial, 800);
        }
        
        // Crear fuegos artificiales de celebración
        function crearFuegosArtificialesCelebracion() {
            // Crear fuegos artificiales cada 500ms para celebración
            for (let i = 0; i < 10; i++) {
                setTimeout(() => {
                    crearFuegoArtificial();
                }, i * 500);
            }
        }
        
        // Detener los fuegos artificiales
        function detenerFuegosArtificiales() {
            clearInterval(fuegosInterval);
        }
        
        // Iniciar corazones flotantes
        function iniciarCorazonesFlotantes() {
            corazonesFlotantesInterval = setInterval(crearCorazonFlotante, 1000);
        }
        
        // Detener corazones flotantes
        function detenerCorazonesFlotantes() {
            clearInterval(corazonesFlotantesInterval);
        }
        
        // Iniciar pétalos
        function iniciarPetalos() {
            petalosInterval = setInterval(crearPetalo, 300);
        }
        
        // Detener pétalos
        function detenerPetalos() {
            clearInterval(petalosInterval);
        }
        
        // Efecto de brillo romántico
        function activarBrilloRomantico() {
            const glow = document.getElementById('romanticGlow');
            glow.classList.add('active');
            
            // Mover el brillo con el mouse
            document.addEventListener('mousemove', moverBrillo);
        }
        
        function desactivarBrilloRomantico() {
            const glow = document.getElementById('romanticGlow');
            glow.classList.remove('active');
            document.removeEventListener('mousemove', moverBrillo);
        }
        
        function moverBrillo(e) {
            const glow = document.getElementById('romanticGlow');
            glow.style.setProperty('--x', `${e.clientX}px`);
            glow.style.setProperty('--y', `${e.clientY}px`);
        }
        
        // Función para crear corazones rotos
        function crearCorazonesRotos() {
            for (let i = 0; i < 15; i++) {
                setTimeout(() => {
                    const brokenHeart = document.createElement('div');
                    brokenHeart.classList.add('broken-heart');
                    
                    // SVG del corazón roto
                    brokenHeart.style.backgroundImage = `url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><g fill="%23ff1493"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.a81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" transform="translate(-2,0)"/><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.a81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" transform="translate(2,0)"/></g></svg>')`;
                    
                    // Posición aleatoria
                    const x = Math.random() * window.innerWidth;
                    const y = Math.random() * window.innerHeight / 2;
                    
                    brokenHeart.style.left = `${x}px`;
                    brokenHeart.style.top = `${y}px`;
                    
                    document.body.appendChild(brokenHeart);
                    
                    // Eliminar después de la animación
                    setTimeout(() => {
                        brokenHeart.remove();
                    }, 3000);
                }, i * 200);
            }
        }
        
        // Inicializar
        window.onload = function() {
            crearEstrellas();
            iniciarPetalos();
        };
    </script>
</body>
</html>

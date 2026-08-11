import ctypes

def tocar_mp3(caminho):
    ctypes.windll.winmm.mciSendStringW(f'open "{caminho}" type mpegvideo alias mp3', None, 0, None)
    ctypes.windll.winmm.mciSendStringW('play mp3', None, 0, None)

arquivo = input("Digite o nome do arquivo mp3 (ex: ex021.mp3): ")
tocar_mp3(arquivo)
input("Pressione Enter para parar...")
ctypes.windll.winmm.mciSendStringW('close mp3', None, 0, None)
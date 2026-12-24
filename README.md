# MagicFlower
This is an Gemini-3.5-flash-lite based agent, where you can insert Flora/Verdure you may encounter in the wild!


import threading
from textwrap import wrap
from tkinter import *
from tkinter import messagebox
import customtkinter as ctk
import docx
from PIL import Image
import io
from tkinter.filedialog import askopenfilename, asksaveasfilename

from click import prompt
from google import genai
from google.genai import types
import time
import re
import webbrowser
from docx import Document
#--------------#
window = ctk.CTk()
window.title("welcome")
ctk.set_appearance_mode("dark")
ctk.set_default_color_theme("blue")
#-------------------------#
img = Image.open("background.png")
bg_image = ctk.CTkImage(light_image=img, dark_image=img, size = (1000, 600))
backgroud = ctk.CTkLabel(window, image=bg_image, text="")
backgroud.place(relwidth=1, relheight=1)
#----------------------------------#

client = genai.Client(api_key="YOUR_API_KEY")
model = "gemini-3.5-flash-lite"
system = ("You are a botanical assistant. When the user provides an image of flower and plant, "
          "return the data split into two explicit sections: translate the headings 'What it is' and 'What it can do'. into requested language"
          " Keep the points concise."
          "At the very end of your response, "
          "you must provide a direct, verified Wikipedia URL "
          "for that specific flower or "
          "its immediate plant family. Do NOT use markdown formatting like ###, **, or *. Write in plain, clean text using normal line breaks and simple dashes -")

#------------------------------------#
def load_compress(image_path):
    img = Image.open(image_path).convert("RGB")
    img.thumbnail((400, 400))
    buffer = io.BytesIO()
    img.save(buffer, format="JPEG", quality=85)
    return buffer.getvalue()


def OpenOpen():
    findpath = askopenfilename(filetypes=[("Image files", "*.jpg  *.jpeg  *.png  *.webp"), ("All files", "*.*")])
    if not findpath:
        return
    openedfile = Image.open(findpath)
    ctk_img = ctk.CTkImage(light_image=openedfile, dark_image= openedfile,size = (400, 400))
    image_display.configure(image=ctk_img)
    image_display.image = ctk_img
    img_base64 = load_compress(findpath)
    clear()
    add_text("Gemini is thinking...")
    threading.Thread(target=flower_analize, args=(img_base64,), daemon=True).start()
    window.title(f"MagicFlower - {findpath}")

def add_text(text):
    chat.configure(state="normal")
    chat.insert("end", text)
    chat.see("end")
    chat.configure(state="disabled")


def flower_analize(img_bytes):
    message = types.Part.from_bytes(data= img_bytes,mime_type="image/jpeg")
    first_chunk =True
    selecte = switch.get()
    prompt = f"Write your entire response ONLY in {selecte}"
    con = [message, prompt]
    try:
        first_chunk = True
        for chunk in client.models.generate_content_stream(model = model, contents=con,config=types.GenerateContentConfig (system_instruction= system, max_output_tokens= 1024)):
            if chunk.text:
                if first_chunk:
                    window.after(0,clear)
                    first_chunk = False
                for char in chunk.text:
                    window.after(0,add_text,char)
                    time.sleep(0.015)
        window.after(0,wiki)
    except Exception:
        window.after(0,clear)
        window.after(0, add_text,"Server busy right now! Please try in a few seconds! Sorry<3")



def wiki():
    text = chat.get(1.0, "end")
    match = re.search(r"https?://\S+wikipedia\.org/\S+", text)
    if not match:
        return
    url = match.group(0)
    start_idx =f"1.0 + {match.start()} chars"
    end_idx =f"1.0 + {match.end()} chars"
    chat._textbox.tag_add("wiki_link", start_idx, end_idx)
    chat._textbox.tag_config("wiki_link", foreground="blue", underline=True)
    chat._textbox.tag_bind("wiki_link","<Button-1>", lambda e: webbrowser.open(url))
    chat._textbox.tag_bind("wiki_link","<Enter>", lambda e:chat._textbox.config(cursor ="hand2"))
    chat._textbox.tag_bind("wiki_link","<Leave>", lambda e:chat._textbox.config(cursor =""))


def SaveAs():
    findpath = asksaveasfilename(defaultextension = "docx",filetypes=[("Notes/Text file", "*.txt"), ("Word Document", "*.docx"), ("Excel (CSV)", "*.csv")])
    if not findpath:
        return
    text = chat.get(1.0, "end").strip()

    if findpath.endswith(".docx"):
        doc = Document()
        doc.add_paragraph(text)
        doc.save(findpath)
    else:
        with open(findpath,"w", encoding="utf-8") as f:
            f.write(text)
    window.title(f"MagicFlower - {findpath}")




def clear():
    image_display.configure(image=None, text ="")
    chat.configure(state ="normal")
    chat.delete("1.0","end")


def about():
   messagebox.showinfo("Help","Google it or join our discord for assistament!")


def Exit() :
    window.destroy()
#-----------------------------------------#
chat = ctk.CTkTextbox(window, width=425, height=600, bg_color="#000001", fg_color="#020B1C", font=("Arial", 14), wrap ="word")
chat.configure(state="disabled")
chat.pack(side ="right",fill="y", expand=False)

image_display = ctk.CTkLabel(window,width=400, height=400, text="")
image_display.place(x= 70, y=40)

switch = ctk.CTkSegmentedButton(window, width=30, height=20, values=["English", "Ελληνικά", "Deutsch","Русский","日本語","中国人","Español"])
switch.place(x=70, y=10)

btn = ctk.CTkButton(window, text="Open", width=200, height=80, command=OpenOpen)
btn.place(x=160, y=450)
#----------------------------#

menubar = Menu(window)
file = Menu(menubar)
menubar.add_cascade(label="File",menu=file)
file.add_command(label= "Open", command= OpenOpen)
file.add_command(label= "SaveAs", command= SaveAs)
file.add_command(label= "Clear", command= clear)
file.add_command(label= "Exit", command= Exit)


help = Menu(menubar)
help.add_command(label="about",command=about)
menubar.add_cascade(label = "Help", menu = help)

lbl1 = ctk.CTkLabel(window, text= "Sammy0n")
lbl1.place (y=590,x=40,anchor ="s")
#---------------------------#

window.geometry("1000x600")
window.resizable(width=False, height=False)
window.config(menu=menubar)
window.mainloop()

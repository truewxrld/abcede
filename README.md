unit Unit1;

{$mode objfpc}{$H+}

interface

uses
  Classes, SysUtils, Forms, Controls, Graphics, Dialogs, StdCtrls, math;

type

  { TForm1 }

  TForm1 = class(TForm)
    Button1: TButton;
    Edit1: TEdit;
    Edit2: TEdit;
    Edit3: TEdit;
    Edit4: TEdit;
    Edit5: TEdit;
    Edit6: TEdit;
    Label1: TLabel;
    Label2: TLabel;
    Label3: TLabel;
    Label4: TLabel;
    Label5: TLabel;
    Label6: TLabel;
    Memo1: TMemo;
    procedure Button1Click(Sender: TObject);
  private

  public

  end;

var
  Form1: TForm1;
  uP,uJ,uR,uS,uB,uTI,uCI,uI,outZ,temp,Num,Denum,InTB,InBB:extended;
  z,uC,uKB,uTIz,uCIz,uIz:Array [0..50000] of extended;
  n:Integer;
  ax,bx,cx:extended;

  procedure Pendek(a,b,c,TB:extended);
  procedure Jangkung(a,b,c,TB:extended);
  procedure Ringan(a,b,c,BB:extended);
  procedure Sedang(a,b,c,BB:extended);
  procedure Berat(a,b,c,BB:extended);
  procedure TidakIdeal(a,b,c,KB:extended);
  procedure CukupIdeal(a,b,c,KB:extended);
  procedure Ideal(a,b,c,KB:extended);
  procedure Fuzzifikasi(TB,BB:extended);
  procedure Inference();
  procedure Defuzzifikasi();
implementation

{$R *.lfm}

{ TForm1 }

procedure TForm1.Button1Click(Sender: TObject);
begin
  memo1.Clear;
  inTB:=strtofloat(Edit1.Text);
  inBB:=strtofloat(Edit2.Text);
  Fuzzifikasi(inTB,inBB);
  memo1.Lines[1]:='uP = '+Format('%.3f', [uP]);
  memo1.Lines[2]:='uJ = '+Format('%.3f', [uJ]);
  memo1.Lines[3]:='';
  memo1.Lines[4]:='uR = '+Format('%.3f', [uR]);
  memo1.Lines[5]:='uS = '+Format('%.3f', [uS]);
  memo1.Lines[6]:='uB = '+Format('%.3f', [uB]);
  memo1.Lines[7]:='';

  Inference();

  Defuzzifikasi();
  for n:=1 to 5 do
  begin
     memo1.Lines[7+n]:='uC['+inttostr(n)+']  = '+Format('%.3f', [uC[n]]);
  end;

  memo1.Lines[13]:='';
  memo1.Lines[14]:='Num = '+Format('%.3f', [Num]);
  memo1.Lines[15]:='Denum = '+Format('%.3f', [Denum]);

  Edit3.Text:=Format('%.2f', [outZ]);
  Edit4.Text:=Format('%.2f', [uTI*100]);
  Edit5.Text:=Format('%.2f', [uCI*100]);
  Edit6.Text:=Format('%.2f', [uI*100]);
end;

procedure Pendek(a,b,c,TB:extended);
begin
  if TB<=b then
    uP:=1.0
  else if (TB>b) and (TB<=c) then
    uP:=1-(TB-b)/(c-b)
  else
    uP:=0.0;
end;

procedure Jangkung(a,b,c,TB:extended);
begin
 if TB>=b then
    uJ:=1.0
  else if (TB>=a) and (TB<b) then
    uJ:=(TB-a)/(b-a)
  else
    uJ:=0.0;
end;

procedure Ringan(a,b,c,BB:extended);
begin
  if BB<=b then
    uR:=1.0
  else if (BB>b) and (BB<=c) then
    uR:=1-(BB-b)/(c-b)
  else
    uR:=0.0;
end;

procedure Sedang(a,b,c,BB:extended);
begin
  if (BB>a) and (BB<=b) then
    uS:=(BB-a)/(b-a)
  else if (BB>b) and (BB<=c) then
    uS:=1-(BB-b)/(c-b)
  else
    uS:=0.0;
end;

procedure Berat(a,b,c,BB:extended);
begin
 if (BB>=b) then
    uB:=1.0
  else if (BB>=a) and (BB<b) then
    uB:=(BB-a)/(b-a)
  else
    uB:=0.0;
end;

procedure TidakIdeal(a,b,c,KB:extended);
begin
  if KB<=b then
    uTI:=1
  else if (KB>b) and (KB<=c) then
    uTI:=1-(KB-b)/(c-b)
  else
    uTI:=0.0;
end;

procedure CukupIdeal(a,b,c,KB:extended);
begin
  if (KB>a) and (KB<=b) then
    uCI:=(KB-a)/(b-a)
  else if (KB>b) and (KB<=c) then
    uCI:=1-(KB-b)/(c-b)
  else
    uCI:=0.0;
end;

procedure Ideal(a,b,c,KB:extended);
begin
  if (KB>=b)then
    uI:=1
  else if (KB>=a) and (KB<b) then
    uI:=(KB-a)/(b-a)
  else
    uI:=0.0;
end;

procedure Fuzzifikasi(TB,BB:extended);
begin
   Pendek(0,120,180,TB);
   Jangkung(120,180,200,TB);

   Ringan(0,40,70,BB);
   Sedang(40,70,100,BB);
   Berat(70,100,200,BB);
end;

procedure Inference();
begin
  {
  R[1]:=I;
  R[2]:=CI;
  R[3]:=TI;
  R[4]:=TI;
  R[5]:=CI;
  R[6]:=I;
  }
  uI:=0;
  uCI:=0;
  uTI:=0;

  {fuzzy inference, max-min method}
  //rule 1 -->
  temp:=min(uP,uR);
  uI:=max(uI,temp);

  //rule 2
  temp:=min(uP,uS);
  uCI:=max(uCI,temp);

  //rule 3
  temp:=min(uP,uB);
  uTI:=max(uTI,temp);

  //rule 4
  temp:=min(uJ,uR);
  uTI:=max(uTI,temp);

  //rule 5
  temp:=min(uJ,uS);
  uCI:=max(uCI,temp);

  //rule 6
  temp:=min(uJ,uB);
  uI:=max(uI,temp);

  //hasil proses max
  uKB[1]:=uTI;
  uKB[2]:=uCI;
  uKB[3]:=uI;
End;

procedure Defuzzifikasi();
begin
  //definisi nilai z untuk 5 nilai diskrit
  z[1]:=0;
  z[2]:=25;
  z[3]:=50;
  z[4]:=75;
  z[5]:=100;

  //mencari uC untuk tiap nilai z
  for n:= 1 to 5 do  //nilai z
  begin
     TidakIdeal(0,25,50,z[n]);
     if (uTI>=uKB[1]) then
        uTIz[n]:= uKB[1]
     else
        uTIz[n]:= uTI;
     //===========
     CukupIdeal(25,50,75,z[n]);
     if uCI>=uKB[2] then
        uCIz[n]:= uKB[2]
     else
        uCIz[n]:= uCI;
     //===========
     Ideal(50,75,100,z[n]);
     if uI>=uKB[3] then
        uIz[n]:= uKB[3]
     else
        uIz[n]:= uI;
     //===========
  end;
  //mencari uC hasil akhir untuk tiap nilai z
  for n:= 1 to 5 do
  begin
     uC[n]:=max(uTIz[n],uCIz[n]);
     uC[n]:=max(uC[n],uIz[n]);
  end;

  //centroid method
  Num:=0;
  for n:= 1 to 5 do
  begin
     Num:=Num+uC[n]*z[n];
  end;

  Denum:=0;
  for n:= 1 to 5 do
  begin
     Denum:=Denum+uC[n];
  end;

  outZ:=Num/Denum;

  //representasi hasil defuzzifikasi
  TidakIdeal(0,25,50,outZ);
  CukupIdeal(25,50,75,outZ);
  Ideal(50,75,100,outZ);
End;


end.
